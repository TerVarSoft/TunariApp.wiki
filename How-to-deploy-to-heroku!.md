https://devcenter.heroku.com/articles/getting-started-with-nodejs#introduction

Deploy from an existing proyect to an existing app:

https://devcenter.heroku.com/articles/git


Instruccions to deploy TunariApp to heroku:

1. Install heroku toolbet
2. In a console: heroku login
3. heroku git:clone servertunari (it has to be cloned into a folder in the same level than tunariApp called TunariAppHeroku).
4. from client folder in TunariApp, run grunt tvsBuild --isProd=true
5.  With source tree, check the changes made in the servertunari repository
6. Commit them
7. git push heroku master.
8. cmd......heroku open
9. code should've been published/deployed.
10. If error check the logs with heroku logs --tail
