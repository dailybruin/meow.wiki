In the meow folder on your local machine and add the following line:<br/>
$ vim .env<br/>
SLACK_ENDPOINT=https://hooks.slack.com/services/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<br/>

join #meow-test-notif on Slack<br/>

> localhost:5000/admin/<br/>
> Sections<br/>
> ADD SECTION +<br/>
> Name: [name of section]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Periodic tasks<br/>
> ADD PERIODIC TASK +<br/>
> Name: [name of task]<br/>
> Task: sendpost<br/>
> press “+” next to “Interval”<br/>
> Every: [int]<br/>
> Period: [select one]<br/>
> SAVE<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Meow settings<br/>
> site_url<br/>
> Setting value: http://localhost:5000<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Meow settings<br/>
> fb_app_secret<br/>
> Setting value: [fb secret]<br/>
> SAVE <br/>

> localhost:5000/admin/<br/>
> Meow settings<br/>
> fb_app_key<br/>
> Setting value: [fb key]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Meow settings<br/>
> twitter_consumer_secret<br/>
> Setting value: [twitter secret]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Meow settings<br/>
> twitter_consumer_key<br/>
> Setting value: [twitter key]<br/>
> SAVE<br/>

> localhost:5000/manage/<br/>
> Twitter/Facebook accounts<br/>
> Connect with Facebook<br/>
> Press ok to everything<br/>
> Choose the section you made above<br/>
> Choose the DB Test page<br/>

> localhost:5000/manage/<br/>
> Twitter/Facebook accounts<br/>
> Connect with Twitter<br/>
> Authorize app<br/>
> Choose the section you made above<br/>
***If you are logged into your personal Twitter account, posts that send to Twitter will send to that account.
