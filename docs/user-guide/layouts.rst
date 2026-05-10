.. _layouts:

Layouts
=======

Neuroglancer can display data in several layouts that control how many
panels are shown and what each panel contains.

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Layout
     - Description
   * - ``4panel-alt``
     - **Default.** 2×2 grid: XY (top-left), YZ (top-right), XZ (bottom-left),
       3D projection (bottom-right).
   * - ``4panel``
     - 2×2 grid: XY (top-left), XZ (top-right), 3D projection (bottom-left),
       YZ (bottom-right).
   * - ``xy``
     - Single cross-section view along the XY plane.
   * - ``xz``
     - Single cross-section view along the XZ plane.
   * - ``yz``
     - Single cross-section view along the YZ plane.
   * - ``3d``
     - 3D projection view.
   * - ``xy-3d``
     - XY cross-section and 3D projection side by side.
   * - ``xz-3d``
     - XZ cross-section and 3D projection side by side.
   * - ``yz-3d``
     - YZ cross-section and 3D projection side by side.

.. _layout-switching:

Switching layouts
-----------------

Using layout buttons
~~~~~~~~~~~~~~~~~~~~

Each panel displays small layout buttons in its top-right corner.
Click a button to switch to the corresponding layout.

Using keyboard shortcuts
~~~~~~~~~~~~~~~~~~~~~~~~

Two keyboard shortcuts cycle through layouts. The target layout depends on which panel the mouse is over when you press the shortcut.

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Key
     - Action
   * - :kbd:`Space`
     - Switches between a single cross-section or 3D view and a ``4panel-alt`` 
       layout. From a combined cross-section + 3D view,
       switches to either the single cross-section view or single 3D view.
   * - :kbd:`Shift+Space`
     - When the mouse is on the cross-section panel, switches between a 
       combined cross-section + 3D view (e.g. ``xy-3d``) and the ``4panel-alt`` 
       layout. When the mouse is on the 3D panel, switches between the 
       ``4panel-alt`` layout and ``4panel`` layout.

