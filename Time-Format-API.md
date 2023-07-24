1. 2023-07-23 21:53:09 : dateTimeFormat(t)   t can be timestamp(millisecond) or timestring(2023-07-24T01:43:33Z)
2. 5000ms => 5s 183840s => 2d 3h : formatDuration
3. today, yestoday: formatRelativeDate
4. 12 hours ago: moment(t).fromNow()