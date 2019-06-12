Require two parameters to get time ago text(date and current date)

examples:

ko.ext.timeAgo(new Date("5/4/2019"),new Date())<br/>
"about a month ago"<br/>
ko.ext.timeAgo(new Date("6/12/2019 12:12 AM"),new Date())<br/>
"about 13 hours ago"<br/>
ko.ext.timeAgo(new Date("6/11/2019 12:12 AM"),new Date())<br/>
"a day ago"<br/>
ko.ext.timeAgo(new Date("6/1/2019 12:12 AM"),new Date())<br/>
"12 days ago"<br/>
ko.ext.timeAgo(new Date("6/1/2013 12:12 AM"),new Date())<br/>
"6 years ago"<br/>