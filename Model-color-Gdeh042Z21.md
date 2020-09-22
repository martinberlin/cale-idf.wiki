* Size: 400 * 300 4.2"  Black/Red
* Controller: UC8276
* Status: Implemented in branch **refactor/oop** but it needs corrections
* [Product page](http://www.e-paper-display.com/products_detail/productId%3D543.html)
* Refresh time: 14 seconds

Like it is this cannot be used. When mixing red close to black it makes a strange effect and black is like "washed out".
Please use [Gdeh042Z96](https://github.com/martinberlin/cale-idf/wiki/Model-color-Gdeh042Z96) model with the same resolution and render speed. 

I coded this following Good diplay Arduino example that uses the default LUT initialization tables that come in UC8276. It seems not to work correctly for me, so I will contact them and ask if they can send another example. 

![Gdeh042Z21](https://user-images.githubusercontent.com/2692928/93889525-95430b80-fce9-11ea-92f9-a4cc8933785e.jpg)
Where it says BLA on first red square should be printed in black. Same with the square below. As mentioned, black color appears like washed out below (or above) the red. 