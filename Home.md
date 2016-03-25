This .NET library is used to provide kernels for kernel methods found in machine learning.

The abstract base class `Kernel<T>` expresses the definition of a kernel, where x<sub>1</sub> and x<sub>2</sub> are of type `T` and φ is some function, possibly unknown, which maps items of type `T` to a vector of finite or infinite dimensions:

![Kernel definition](http://s12.postimg.org/n0dxz10yl/Kernel_definition.png)

In order for a kernel implementation to be valid, meaning that there exists some function φ to express the kernel in the above dot product form, it has to be positive definite, i.e. to fulfill the Mercer's condition. The included implementations of `Kernel<T>` and their supported combinations all comply to this condition. For any new derivation of `Kernel<T>`, it is the developer's duty to fulfill the condition.

The included kernels are:
* `LinearKernel` and `SparseLinearKernel`: Linear kernels for dense and sparse vectors respectively.
* `RbfKernel` and `SparseRbfKernel`: Gaussian kernels for dense and sparse vectors respectively.
* `StringKernel<C>`: Kernel for generic strings where 'characters' can be of any type `C`. It is an implementation of the 'all-substrings kernel' as introduced by [Vishwanathan and Smola (2004)](http://www.stat.purdue.edu/~vishy/papers/VisSmo04.pdf). Note that in order to preserve its linear performance O(n) where n is the length of strings passed in a method, the `HashCode` and `Equals` implementations of type `C` must have O(1) performance.