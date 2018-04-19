In the meow folder on your local machine and join #meow-test-notif on Slack:
$ vim .env
add: SLACK_ENDPOINT=https://hooks.slack.com/services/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

> localhost:500/admin/
> Sections
> ADD SECTION +
> Name: <name of section>
> SAVE

> localhost:500/admin/
> Periodic tasks
> ADD PERIODIC TASK +
> Name: <name of task>
> Task: sendpost
> press “+” next to “Interval”
> Every: <int>
> Period: <select one>
> SAVE
> SAVE

> localhost:500/admin/
> Meow settings
> site_url
> Setting value: http://localhost:5000
> SAVE

> localhost:500/admin/
> Meow settings
> fb_app_secret
> Setting value: <fb secret>
> SAVE 

> localhost:500/admin/
> Meow settings
> fb_app_key
> Setting value: <fb key>
> SAVE

> localhost:500/admin/
> Meow settings
> twitter_consumer_secret
> Setting value: <twitter secret>
> SAVE

> localhost:500/admin/
> Meow settings
> twitter_consumer_key
> Setting value: <twitter key>
> SAVE

> localhost:500/manage/
> Twitter/Facebook accounts
> Connect with Facebook
> Press ok to everything
> Choose the section you made above
> Choose the DB Test page

> localhost:500/manage/
> Twitter/Facebook accounts
> Connect with Twitter
> Authorize app
> Choose the section you made above
***If you are logged into your personal Twitter account, posts that send to Twitter will send to that account.