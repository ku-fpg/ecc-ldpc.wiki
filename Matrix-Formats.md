There are several Matrix formats in ecc-lpdc, that help when implementing LDPC.

### Matrix

module                   | Bit | Sparse | Unboxed | Notes |
-------------------------|-----|--------|---------|-------|
`Data.BitMatrix.Alist`   |  :white_check_mark:   | :white_check_mark: | - | often used for LDPC (to make sparse)
`Data.BitMatrix.Matlab`   |  :white_check_mark:   |        -          | - | rows and columns of 0 / 1
`Data.BitMatrix.Sparse`   |  :white_check_mark:   | :white_check_mark: | - | optimized sparse matrix
`Data.BitVector.Word64`   | :white_check_mark: | compact | :white_check_mark: | Vector of Bit Vector 
`Data.Matrix.Matlab` | - | - | - | regular matrix
`Data.Matrix.QuasiCyclic` | - | only stores every n-th row | - | -

### Vector

module                   | Bit | Sparse | Unboxed | Notes
-------------------------|-----|--------|---------|------
`Data.BitVector.Sparse` | :white_check_mark: | :white_check_mark: | - | list of set bit
`Data.BitVector.Word64` | :white_check_mark: | compact | :white_check_mark: | vector of Word64






