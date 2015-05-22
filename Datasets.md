### Economical Dataset
- Possible one: http://economics.mit.edu/faculty/angrist/data1/data/angkru1991

Also, several interesting datasets could be found here.
https://www.aeaweb.org/articles.php?doi=10.1257/jep.28.2
Could someone take a look at this and make a quick summary of what opportunities are there?  

### MNIST
We just tried this digit recognition dataset, and achieved an accuracy of 95% when recognizing digit 9. Ye will take a look at the economical dataset later.

### Cov Type

The first 20000 data points from Cov Type data were tested. Results from asgd, implicit and glm were compared. The accuracy rate for classification was around 70%. The accuracy rates of asgd, implicit and glm were similar. However, the estimated coefficients were somehow different. We thought sgd and implicit had not converged. Another possible explanation was that the coefficients in this dataset might change over iterations, so the nature of the data was different from our binomial model.

*Note:* For simulated binomial distribution data, asgd, implicit and glm produced similar estimates.

### medfly
To be used for Cox proportional hazards model.

### Others
* rcv1
* covtype
* delta
* mnist9
* sido
* alpha
* beta
* gamma
* epsilon
* zeta
* fd
* ocr
* dna