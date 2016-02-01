![balance_1](https://cloud.githubusercontent.com/assets/12182426/9115856/853c9bc8-3c61-11e5-9484-82ff48b81443.jpg)
![balance_2](https://cloud.githubusercontent.com/assets/12182426/9115862/8b68a47e-3c61-11e5-8a58-82e2b0a58981.jpg)
![balance_3](https://cloud.githubusercontent.com/assets/12182426/9115866/8ebd0624-3c61-11e5-931a-44aee147d2b8.jpg)

**Remarks:**  <br>
1. In order to get CONTENT or TOTAL_FUX for more than one variable (NOD_VALUE), make for each variable its own #OUTPUT instance.  <br>
2. Fluxes are projected normal to a plane (or a line in case of a 2D domain). A plane vector determines the direction of positive flux. Take care that the normal vector to an #OUTPUT instance is unique. This means, a $GEO_TYPE surface should be plane and a line should be straight.
  <br><br>
By the way, the algorithm to direct the normal vector is:
```
void CElem::DirectNormalVector()
{

	for (int i = 0; i < 3; i++) // loop over x, y, z
	if (normal_vector[i] < 0)
		InvertNormalVector();
	 
}
```
  