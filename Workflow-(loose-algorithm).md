1. generate the "real" data, called df, three binary columns, _class_, _test1_, _test2_. 
**Class is used to get the se's and sp's for the "real" data**. That way, the hui method can be checked against truth. 

1. For practice, I used gen_data_bootstrap to show that if class is known, bootstrapping is a good way to make a synthetic data set. In a paper be sure to note that bootstrapping is better than TVAE for the simple problems, but for the wisconsin dataset TVAE might be better.

1. Next step, try it with estimated class propensities. But how to get class propensities??

1. In the real world we do no know class, but we need a rough idea of the class proportion so that we can make our synthetic dataset have a different class proportion for the hui model. 

But If I'm doing that, why not just do a bayesian model??
can I do empirical bayes??
1. I use a simple bayesian model to do that, and the average the predicted class probabilities to estimate the class proportion. That way, I can pick something very different for the synthetic set. 

3. then drop "latent_class_propostions" it is just a wild approximation (or perhaps use it in tvae)

3. use df$test1 and df$test2 to create a synthetic dataset, **synth_df**

4. run hui and walter on df (with no class varaible) and synth_df.

5. compare se and sp from hui to the original "real" data as defined using class.