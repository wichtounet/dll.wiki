This documentation is a work in progress and is subject to change. 

TODO: Note about dll_template

# get DLL #

DLL uses submodules, so you must add "--recursive" when you use git clone.
Then, you can update DLL by type : "git submodule update --init --recursive"

# Compilation #

To compile DLL, you need a recent compiler because of the extensive use of C++11 and C++14. For this reason, you need a least g++ 4.9 or clang 3.4. 

_Some Linux distribution have an easy way to install g++-4.9._

## make ##

You have to be careful if you have multiple version of g++. You can avoid some troubles if you specify g++-4.9 in parameters like this:

```
make CXX=g++-4.9 LD=g++-4.9
```

You can significally decrease the compilation's time by adding -jN (N being the number of cores you have) option to make. 

## Manually compile your code ##

If you want to try to write your own code that use DLL, you can compile by hand with g++.

Don't forget to add the include paths.

```
g++-4.9 main.cpp -I /path_to_dll/dll/include -I /path_to_dll/dll/etl/include -I /path_to_dll/dll/mnist/include -I /path_to_dll/dll/nice_svm/include -std=c++1y -fomit-frame-pointer -DNDEBUG
```

# Restricted Boltzmann machine #

## Use a simple Restricted Boltzmann machine for features extraction ##

### Create our first RBM ###
Before creating our first RBM, we need to add somes includes:

```Cpp
#include "dll/rbm.hpp"
#include "dll/dyn_rbm.hpp"
```

Now we are able to create a RBM.
```Cpp
dll::rbm_desc<100, 5>::rbm_t rbm;
```
This rbm must be fill with samples of size 100, and the output will be of size 5.

The input for train our rbm can be a vector of vector of double
```Cpp
std::vector<std::vector<double>> v(200);
```
In our case, we have 200 samples of "what your want"

Then we can fill our top vector for reach something like 
```
 v
[v0]   -> vector of double, size of 100
[v1]   -> vector of double, size of 100
[...]  -> vector of double, size of 100
v[199] -> vector of double, size of 100
```
By example, we can use a simple lambda function

```Cpp
for_each(v.begin(), v.end(), [](auto &x)
{
    for(int i = 0; i < 100;i++)
    {
        x.push_back(0.1);
    }
});
```

Now, we are able to train our rbm with our training set (vector of vector that we just created)

```Cpp
rbm.train(v.begin(), v.end(),50);
```

If you compile and run this code, you will have something like that of the screen
```
Train RBM with "Contrastive Divergence"
RBM: 100 -> 5
With parameters:
   learning_rate=0.1
epoch 0 - Reconstruction error: 0.01496 - Free energy: 6.983 - Sparsity: 0.49813
epoch 1 - Reconstruction error: 0.00032 - Free energy: 8.481 - Sparsity: 0.75265
epoch 2 - Reconstruction error: 0.00027 - Free energy: 7.792 - Sparsity: 0.79057
epoch 3 - Reconstruction error: 0.00026 - Free energy: 7.327 - Sparsity: 0.81498
epoch 4 - Reconstruction error: 0.00016 - Free energy: 6.862 - Sparsity: 0.83479
epoch 5 - Reconstruction error: 0.00020 - Free energy: 6.809 - Sparsity: 0.83865
epoch 6 - Reconstruction error: 0.00015 - Free energy: 6.578 - Sparsity: 0.84976
epoch 7 - Reconstruction error: 0.00017 - Free energy: 6.425 - Sparsity: 0.85463
epoch 8 - Reconstruction error: 0.00014 - Free energy: 6.266 - Sparsity: 0.86130
epoch 9 - Reconstruction error: 0.00016 - Free energy: 6.242 - Sparsity: 0.86347
epoch 10 - Reconstruction error: 0.00012 - Free energy: 5.975 - Sparsity: 0.87197
epoch 11 - Reconstruction error: 0.00011 - Free energy: 5.870 - Sparsity: 0.87487
epoch 12 - Reconstruction error: 0.00012 - Free energy: 5.761 - Sparsity: 0.87756
epoch 13 - Reconstruction error: 0.00010 - Free energy: 5.727 - Sparsity: 0.87971
epoch 14 - Reconstruction error: 0.00008 - Free energy: 5.576 - Sparsity: 0.88351
epoch 15 - Reconstruction error: 0.00010 - Free energy: 5.582 - Sparsity: 0.88361
epoch 16 - Reconstruction error: 0.00011 - Free energy: 5.538 - Sparsity: 0.88572
epoch 17 - Reconstruction error: 0.00012 - Free energy: 5.566 - Sparsity: 0.88573
epoch 18 - Reconstruction error: 0.00012 - Free energy: 5.584 - Sparsity: 0.88682
epoch 19 - Reconstruction error: 0.00009 - Free energy: 5.337 - Sparsity: 0.89203
epoch 20 - Reconstruction error: 0.00010 - Free energy: 5.349 - Sparsity: 0.89234
epoch 21 - Reconstruction error: 0.00010 - Free energy: 5.293 - Sparsity: 0.89440
epoch 22 - Reconstruction error: 0.00010 - Free energy: 5.183 - Sparsity: 0.89618
epoch 23 - Reconstruction error: 0.00010 - Free energy: 5.218 - Sparsity: 0.89649
epoch 24 - Reconstruction error: 0.00009 - Free energy: 5.148 - Sparsity: 0.89854
epoch 25 - Reconstruction error: 0.00008 - Free energy: 5.048 - Sparsity: 0.90101
epoch 26 - Reconstruction error: 0.00010 - Free energy: 5.120 - Sparsity: 0.89974
epoch 27 - Reconstruction error: 0.00007 - Free energy: 4.982 - Sparsity: 0.90287
epoch 28 - Reconstruction error: 0.00009 - Free energy: 5.030 - Sparsity: 0.90213
epoch 29 - Reconstruction error: 0.00008 - Free energy: 4.895 - Sparsity: 0.90488
epoch 30 - Reconstruction error: 0.00008 - Free energy: 4.935 - Sparsity: 0.90505
epoch 31 - Reconstruction error: 0.00008 - Free energy: 4.808 - Sparsity: 0.90662
epoch 32 - Reconstruction error: 0.00009 - Free energy: 4.882 - Sparsity: 0.90613
epoch 33 - Reconstruction error: 0.00007 - Free energy: 4.770 - Sparsity: 0.90846
epoch 34 - Reconstruction error: 0.00009 - Free energy: 4.784 - Sparsity: 0.90817
epoch 35 - Reconstruction error: 0.00009 - Free energy: 4.837 - Sparsity: 0.90813
epoch 36 - Reconstruction error: 0.00008 - Free energy: 4.675 - Sparsity: 0.91076
epoch 37 - Reconstruction error: 0.00007 - Free energy: 4.643 - Sparsity: 0.91158
epoch 38 - Reconstruction error: 0.00007 - Free energy: 4.594 - Sparsity: 0.91247
epoch 39 - Reconstruction error: 0.00007 - Free energy: 4.599 - Sparsity: 0.91272
epoch 40 - Reconstruction error: 0.00006 - Free energy: 4.528 - Sparsity: 0.91388
epoch 41 - Reconstruction error: 0.00007 - Free energy: 4.563 - Sparsity: 0.91366
epoch 42 - Reconstruction error: 0.00006 - Free energy: 4.483 - Sparsity: 0.91518
epoch 43 - Reconstruction error: 0.00008 - Free energy: 4.577 - Sparsity: 0.91380
epoch 44 - Reconstruction error: 0.00010 - Free energy: 4.633 - Sparsity: 0.91340
epoch 45 - Reconstruction error: 0.00007 - Free energy: 4.528 - Sparsity: 0.91566
epoch 46 - Reconstruction error: 0.00006 - Free energy: 4.433 - Sparsity: 0.91695
epoch 47 - Reconstruction error: 0.00009 - Free energy: 4.491 - Sparsity: 0.91641
epoch 48 - Reconstruction error: 0.00006 - Free energy: 4.415 - Sparsity: 0.91769
epoch 49 - Reconstruction error: 0.00006 - Free energy: 4.394 - Sparsity: 0.91822
Training took 4s
```

We can now use this RBM for retreive features from a sample. 

```Cpp
std::vector<double> act;
for(int i = 0; i < 100;i++)
{
    act.push_back(0.1);
}
auto res = rbm.activation_probabilities(act);
```

where "res" is a vector of double.

you can print this with a simple for loop:

```Cpp
for(auto x: res)
{
    std::cout << x << " ";
}
std::cout << std::endl;
```
