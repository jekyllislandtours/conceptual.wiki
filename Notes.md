### Faster Faceting
Add concepts that will be facets as early as possible to the db and use non-pooled int array faceting.
Anecdotally, a ~ 140 ms improvement in overall response times was observed during testing; ~ 450 ms -> ~ 310 ms, with ~ 600 static facets.
See `conceptual.alpha.faceting/to-many-relations-by-frequency`
