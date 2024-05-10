**BRINGING IN RAW 8-BIT VALUES**
8-bit raw values get transformed to double precision values upon being pulled into any ISIS program, even if you leave it as UnsignedByte.

In this case, zeroes will be changed to special pixels (low - not sure which one), and 255 values will be converted to special pixels(high - not sure which one). 

If you expect these values to come in as raw 8-bit, you will never find them since they are automatically converted upon input. 

**DIFFERENCE BETWEEN PROCESSCUBE AND STARTPROCESS**

`ProcessByLine p;`
`p.ProcessCube`
`p.ProcessCubeInPlace`
`p.StartProcess`

Unknown
