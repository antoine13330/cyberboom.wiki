Cyberboom is using the GitFlow system.

Explanation : 

## 1. Lasting branches : 
*  **Master** : The main and stable branch. This is the one used for releases only and _can only be supplied by develop's release branch_.

*  **Develop** : Develop is the test dev branch where all features are merged in. It is used to detect bugs, ui or performance problems.

## 2. Dynamic branches : 
> All the dynamic branches should begin by the given prefix + reason
* **feature/** :  all new features in development. _Should only be forked from develop_

* **hotfix/** : fix branch. _Should only be forked from master_

* **release/** : pre prod branch, between develop and master 


## 3. Continuous deployment:

For management persepctiv we added the continuous deployment with prod preview etc via Vercel. Each merged branch inside dev and dev from master should all have a working preview link provided by Vercel.

⚠️ **All Vercel test HAVE TO pass before merging.**

