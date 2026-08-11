TAG board — reference-style Isaac Sim USD

Geometry source: board_3d_225x255.stl
Board extents: (np.float64(0.225), np.float64(0.255), np.float64(0.012)) m
Stage units: metersPerUnit = 1
Up axis: Z
Visible prim: /World/mesh_0
Material: /World/Looks/Material

Changes made to match the supplied reference asset's rendering style:
- Single visible Mesh prim, similar to the supplied reference asset.
- Explicit face-varying normals for every triangle.
- MaterialBindingAPI with an OmniPBR MDL material.
- UsdPreviewSurface fallback for non-Isaac USD viewers.
- No DomeLight, DistantLight, camera, or other lighting is embedded in the board asset.
  Lighting should come from the Isaac Sim scene, which avoids the strange/overlit appearance.
- Static exact mesh collision is enabled on the same mesh.

Geometry dimensions remain 225 x 255 mm, board thickness 4 mm, and wall height 8 mm above the board.
