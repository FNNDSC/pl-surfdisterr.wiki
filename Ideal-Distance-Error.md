## Key Points

- ideal distance error is typically ~0.3 (_not_ 0.0)
- ideal distance error depends on volume and number of triangles

## Figure

![Display slice view](https://github.com/FNNDSC/pl-surfdisterr/assets/20404439/57a6d3b7-d409-48e3-b616-637446f813c4)

Although the _green_ surface is visually a better representation of the mask's shape, since the _red_ surface's vertices stick to the voxel boundary, its distance error is undesirably small. This problem is also apparent by how the _red_ surface's smoothness error is large.

| Color | Description         | Mean smoothness error | Mean distance error | stdev distance error | 3D surface image |
|-------|---------------------|-----------------------|---------------------|----------------------|------------------|
| Green | perfect sphere      |  0.0006               | 0.3120              | 0.2450               | ![perfect sphere surface](https://github.com/FNNDSC/pl-surfdisterr/assets/20404439/2a7f0ab3-3674-49a5-9b9e-696964477949) |
| Red   | Over-fitted surface |  0.7718               | 0.0091              | 0.0079               | ![overfitted surface](https://github.com/FNNDSC/pl-surfdisterr/assets/20404439/585f0e05-fac8-42ba-b435-36a0c4f612e1) |



