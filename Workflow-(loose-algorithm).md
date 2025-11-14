1. generate the "real" data, called df, three binary columns, _class_, _test1_, _test2_. 
**Class is used to get the se's and sp's for the "real" data**

2. In the real world we do no know class, but we need a rough idea of the class proportion so that we can make our synthetic dataset have a different class proportion for the hui model. I use a simple bayesian model to do that. 

3. then drop "latent_class" it is just a wild approximation (or perhaps use it in tvae)

3. use df$test1 and df$test2 to create a synthetic dataset, **synth_df**

4. run hui and walter on df (with no class varaible) and synth_df.

5. compare se and sp from hui to the original "real" data as defined using class.