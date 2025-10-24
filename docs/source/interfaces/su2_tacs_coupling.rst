Coupling SU2 and TACS for Static Aeroelastic Analysis
=====================================================

This guide outlines the steps needed to run a steady aeroelastic workflow that couples
SU2 on the aerodynamic side with TACS on the structural side. The process follows a
classical staggered (partitioned) coupling: SU2 advances the flow, exports the surface
loads, TACS computes the structural deflections produced by those loads, and the
updated displacements are transferred back to SU2 before the next fluid solve.

Overview of the Coupling Loop
-----------------------------

The coupling requires three ingredients:

* A shared aerodynamic/structural interface mesh or a pair of meshes related by a
  transfer operator.
* A method to pass aerodynamic loads from SU2 into TACS as an external right-hand
  side.
* A method to return the structural displacements from TACS to SU2 and drive the
  mesh deformation.

During each outer fixed-point iteration the workflow performs the following steps:

1. Solve the CFD system in SU2 with the current structural deflection.
2. Integrate surface pressures and shear stresses on the coupling markers and
   collect them as interface loads.
3. Map the loads to the structural degrees of freedom and call
   :py:meth:`~tacs.pytacs.problems.StaticProblem.solve` with the mapped load vector
   (pass it through the ``Fext`` argument).
4. Extract the converged structural displacements and transfer them back to the
   SU2 interface.
5. Update the SU2 mesh using its deformation subsystem and repeat until the loads
   and displacements converge.

Preparing the SU2 Configuration
-------------------------------

Configure the SU2 case so the solver knows which surfaces participate in the
fluid–structure exchange:

* Tag the shared interface with both ``MARKER_FLUID_INTERFACE`` and
  ``MARKER_FLUID_LOAD`` so SU2 stores integrated loads and applies deformations on
  the same surface.
* Enable an interpolation scheme through ``KIND_INTERPOLATION`` (for example an
  RBF or conservative projection) to project loads and displacements between the
  SU2 surface mesh and the TACS structural mesh.
* Tune the fixed-point relaxation controls (``RAMP_FSI_ITER``,
  ``STAT_RELAX_PARAMETER``, ``AITKEN_DYN_*``, ``BGS_RELAXATION``) to stabilize the
  iteration when large structural deformations occur.
* Set ``MARKER_DISPLACEMENT`` to the same interface marker so SU2 applies the
  TACS displacements when deforming the mesh.

Building the Multiphysics Driver
--------------------------------

SU2's multiphysics infrastructure provides a natural location for the coupling
logic:

* Create a master configuration with ``SOLVER = MULTIPHYSICS`` whose
  ``CONFIG_LIST`` includes the SU2 fluid zone and a placeholder structural zone.
  This file controls the outer/inner iteration counts and allows you to reuse the
  standard SU2 drivers.
* If SU2 is not used for the structural analysis, keep the structural config as a
  stub while you hand off the structural update to TACS. The multiphysics driver
  still expects the zone entries to exist even when the solve is delegated to
  external code.

Transferring Loads to TACS
--------------------------

After every SU2 CFD solve, read the load file associated with the
``MARKER_FLUID_LOAD`` interface (either the per-marker load text files or the
conservative interpolation exchange file if conservative interpolation is
active). Project those loads onto the structural coupling nodes, ensuring the
resulting vector matches the ordering of the structural degrees of freedom.

In TACS, assemble the external right-hand side and solve the static structural
problem::

    struct_prob = fea.createStaticProblem(name="aeroelastic")
    struct_prob.solve(Fext=aero_load_vector)

Once the solve converges, call
:py:meth:`~tacs.pytacs.problems.StaticProblem.getVariables` to retrieve the nodal
states or
:py:meth:`~tacs.pytacs.problems.StaticProblem.getForces` to confirm the load
balance across the interface.

Feeding Displacements Back to SU2
---------------------------------

Convert the structural displacement vector into SU2's marker-based displacement
format (direction vector plus magnitude for each marker entry). Write the data
into the file expected by SU2's mesh deformation routine and trigger the mesh
update before the next CFD call. Apply optional relaxation (either the simple
``STAT_RELAX_PARAMETER`` scalar or the Aitken dynamic scheme) when combining the
new displacement field with the previous iteration.

Automating the Fixed-Point Loop
-------------------------------

The script ``parallel_computation_fsi.py`` bundled with SU2 demonstrates how to
run SU2 from Python, exchange interface data, and apply relaxation. Use it as a
starting point by inserting calls to your TACS coupling code in place of SU2's
built-in structural solver. Each outer iteration should:

1. Call ``SU2.run.CFD`` to advance the flow solution.
2. Read and transfer the SU2 loads to the structural mesh.
3. Solve the TACS structural problem and extract interface displacements.
4. Relax and write the displacements to SU2, then invoke the mesh deformation.

Continue iterating until both the aerodynamic loads and structural deflections
stabilize within your tolerance. Once convergence is reached you can postprocess
structural stresses, aerodynamic coefficients, or gradients (if using adjoint
solvers) using the final coupled solution.
