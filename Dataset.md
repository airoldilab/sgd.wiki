## Dataset For Testing

### Economical Dataset
- Haven't found yet.

### Cov Type

The first 20000 data points from Cov Type data were tested. Results from asgd, implicit and glm were compared. The accuracy rate for classification was around 70%. The accuracy rates of asgd, implicit and glm were similar. However, the estimated coefficients were somehow different. We thought sgd and implicit had not converged. Another possible explanation was that the coefficients in this dataset might change over iterations, so the nature of the data was different from our binomial model.

*Note:* For simulated binomial distribution data, asgd, implicit and glm produced similar estimates.
