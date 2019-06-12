Require two parameters to get time ago text(date and current date)

examples:

ko.ext.timeAgo(new Date("5/4/2019"),new Date())
"about a month ago"
ko.ext.timeAgo(new Date("6/12/2019 12:12 AM"),new Date())
"about 13 hours ago"
ko.ext.timeAgo(new Date("6/11/2019 12:12 AM"),new Date())
"a day ago"
ko.ext.timeAgo(new Date("6/1/2019 12:12 AM"),new Date())
"12 days ago"
ko.ext.timeAgo(new Date("6/1/2013 12:12 AM"),new Date())
"6 years ago"