# Set reference frame in Blender
- Using a high-resolution mesh is fine, since we do not need real-time performance during annotation
- Load the mesh in Blender as an STL (File -> Import...)
- Reposition and reorient the object so that the origin is at the bottom center of the object, the x direction points in the "shorter" direction of the object, and z points out. Typical procedure:
  - Tools -> Set Origin -> Geometry to Origin
  - Adjust the transform using the axes
- Export as OBJ. Before exporting be sure to select "X axis" forward and "Z axis" up
- Verify the reference frame is correct by opening the mesh in MeshLab and select Render -> Show Axis

Other helpful Blender tips:
- Set the 3D cursor to the origin: Shift+S -> Cursor to Center
- Tools -> Set Origin -> Origin to 3D cursor
- Next to "Object Mode" in the bottom panel, choose either the arrow or the arc to translate/rotate the object
- Numeric values for translation and rotation can be typed in the right panel under the Object menu (orange cube icon)

# Convert to PCD
`/usr/bin/pcl_mesh_sampling INPUT.obj OUTPUT.pcd`