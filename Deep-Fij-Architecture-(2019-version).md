* This change to the overall architecture came from me playing with cats, cats-effect, fs2 and doobie.
* `slick` is cool, but it is going away in favor of `doobie`.
* Seemingly against all odds, I'm going to have to roll my own job scheduler, because all the libraries I've been able to find suck.
* The `com.fijimf.deepfij` package will encompass the various facets/aspects of the website.
* The different parts (currently) are:
  * `auth` - facilitate the Silhouette auth plugin
  * `jobs` - job scheduler for other services
  * `news` - RSS and news site scraping
  * `predictions` - predicting scores and game outcomes
  * `profile` - personalization for users
  * `schedule` - games, teams, conferences, results, etc.
  * `scraping` - retrieval of schedule (and possibly other) data from websites
  * `staticpages` - serving static/semi-static content from S3
  * `statistics` - calculation and manipulation of computed models
* Each of those will have model, services, and possibly util sub-packages.
* _In general_, the services will have the effectful external connections (doobie, S3, http-req) injected.
* _In general_, the controllers will have the services injected.
* _In general_, the service will return IO's and controllers will call IO.unsafeToFuture
* While there are no immediate plans to move, such an architecture would facilitate breaking up the play monolith into discrete microservices (nanoservices?) which could be independently deployed, run and scaled.
* The largest drawback is that this is a serious ***Big Bang*** refactoring.  There are not a lot of intermediate steps which leave me with working software.