In the meow folder on your local machine add the following line:<br/>
$ vim .env<br/>
SLACK_ENDPOINT=[slack endpoint]<br/>

join #meow-test-notif on Slack<br/>

> localhost:5000/admin/<br/>
> Go to: Sections<br/>
> ADD SECTION +<br/>
> Name: [name of section]<br/>
> Facebook account handle: DB Test<br/>
> Facebook page id: [Go to the DB Test page and get it from the URL (You should be an admin)]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Go to: Periodic tasks<br/>
> ADD PERIODIC TASK +<br/>
> Name: [name of task]<br/>
> Task: sendpost<br/>
> press “+” next to “Interval”<br/>
> Every: [int]<br/>
> Period: [select one]<br/>
> SAVE<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Go to: Meow settings<br/>
> Go to: site_url<br/>
> Setting value: http://localhost:5000<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Go to: Meow settings<br/>
> Go to: fb_app_secret<br/>
> Setting value: [fb secret]<br/>
> SAVE <br/>

> localhost:5000/admin/<br/>
> Go to: Meow settings<br/>
> Go to: fb_app_id<br/>
> Setting value: [fb key]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Go to: Meow settings<br/>
> Go to: twitter_consumer_secret<br/>
> Setting value: [twitter secret]<br/>
> SAVE<br/>

> localhost:5000/admin/<br/>
> Go to: Meow settings<br/>
> Go to: twitter_consumer_key<br/>
> Setting value: [twitter key]<br/>
> SAVE<br/>

> localhost:5000/manage/<br/>
> Go to: Twitter/Facebook accounts<br/>
> Click: Connect with Facebook<br/>
> Press ok to everything<br/>
> Choose the section you made above<br/>
> Choose the DB Test page<br/>

> localhost:5000/manage/<br/>
> Go to: Twitter/Facebook accounts<br/>
> Click: Connect with Twitter<br/>
> Click: Authorize app<br/>
> Choose the section you made above<br/>
***If you are logged into your personal Twitter account, posts that send to Twitter will send to that account.
