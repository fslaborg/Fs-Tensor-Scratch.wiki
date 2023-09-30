# Summary
Our approach to establishing what the FsLab ecosystem is missing in terms of a 'goto' package for performant numerical algebra, was done according to the **G**(oal), **R**(eality), **O**(ptions), **W**(ay forward) flow. The main outcomes are: 
- Tensor<T> is the central concept, meaning a multi-dimensional array of type T, not constrainted to 2 dimensions.
- Operations/Algorithms on the Tensor<T> objects will be dispatched to third party packages via "Providers", e.g. to TorchSharp. Relevant algorithms are svd, eig, linear solves,.. .
- **Finding a suitable abstraction for a Provider is the core challenge of making the library work**; a playground will be setup to iterate on ideas.
- The aim is to make a FsTensor package where the Tensor<T> data structure will have it's own module for indexing, reshaping, broadcasting,... A second part/module within the package will be for Algorithms and will contain the definition of Provider(s).

Below are photos taken from the notes made during our discussions.

# Goal
![IMG_4040](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/267a776e-48ef-4819-8650-c742663099ac)

# Reality
![IMG_4037](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/16d3716b-7d21-4e9e-8757-70fe43d6f34d)

# Options
![IMG_4036](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/6f084ed1-0888-480e-b176-61170a191532)
![options2](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/323e96a2-1d3f-4090-ad59-7a405075f1cf)

# Way forward
![part1](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/c4376439-52b6-4fe5-8049-f738188187a9)
![part2](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/20b91b0f-4cd0-4963-83a7-9555ee338998)
![part3](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/f1479f17-7bd9-4b9e-84af-e2f61cc6c04c)
![part4](https://github.com/fslaborg/Fs-Tensor-Scratch/assets/41119870/65a4a913-3b96-4ffe-8c53-74a0fe6bf208)







