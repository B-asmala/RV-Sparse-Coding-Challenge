# RV-Sparse Coding Challenge

in this repo i implemented the sparse_multiply function that does matrix-vector multiplication after constructing the matrix in compressed sparse row (CSR) format

## What the function does
1- Converts a dense matrix into CSR representation:
- out_nnz: number of non-zero elements in the matrix
- values: non-zero values from the matrix
- col_indices: column index of each value
- row_ptrs: start index of each row in values

2- Performs matrix-vector multiplication:
`y=A×x`

using the previously calculated representation.

## Run

```
gcc challenge.c -o run -lm
./run
```