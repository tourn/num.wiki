The recipe picking algorithm could be biased to suggest recipes that make the user's diet more varied or healthy. i.e. If I had pasta 4 times this week already, it's less likely to suggest more pasta. 

For this to work, recipes need to be classified/tagged based on their ingredients, or categories thereof. It is unclear what a good level of granularity for these classifications looks like. While Carbs/Protein seems a bit too crude, going into more detail will likely quickly get difficult and tedious.

Perhaps this could be derived from the recipe's ingredient list (if there is one), but then we'd need an ingredient database (which is even more pain to manage). Maybe there's a public database with this kind of information? How would this deal with recipes that are not in english?

There also needs to be some kind of nutritional model that a user can choose, that defines the distribution of different nutrients that get eaten per week. This could include soft limits like "Try to eat 5 units of green vegetables per week" but also hard limits like "Eat meat only twice per week" or not at all.

This of course depends on the user tracking most of the meals they eat - otherwise the suggestions will be wildly inaccurate.