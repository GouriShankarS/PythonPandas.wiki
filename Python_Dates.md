## 1. datetime.date
from datetime import date

create a date object representing March 1, 2023 , 
start_date = date(2023, 3, 1)

extract information such as the year, month, and day
,year = start_date.year
, month = start_date.month
, day = start_date.day

get the day of the week (Note: Monday is coded as 0, and Sunday as 6)
, weekday = start_date.weekday()

the date can be formatted as a string if needed
, date_str = start_date.strftime('%Y-%m-%d')

## 2. datetime.time
from datetime import time

create a time object with the microsecond granularity
, end_time = time(15, 45, 30, 500000)

get the hour and minute
,hour = end_time.hour
, minute = end_time.minute
, second = end_time.second
, microsecond = end_time.microsecond

## 3. datetime.datetime
from datetime import time

create a time object with the microsecond granularity
, end_time = time(15, 45, 30, 500000)

get the hour and minute
, hour = end_time.hour
, minute = end_time.minute
, second = end_time.second
, microsecond = end_time.microsecond

## 4. datetime.timedelta

from datetime import timedelta

create a timedelta object representing 3 hours and 15 minutes
, event_duration = timedelta(hours=3, minutes=15)

get the total duration in seconds
, event_duration_seconds = event_duration.total_seconds()

add the duration to a start time to get an end time
, event_start_time = datetime(2023, 3, 1, 18, 15)
, event_end_time = event_start_time + event_duration

## 5. Convert a String to a datetime Object in Python Using datetime.strptime()
* %Y: 4-digit year
* %y: 2-digit year
* %m: 2-digit month (01-12)
* %d: 2-digit day of the month (01-31)
* %H: 2-digit hour (00-23)
* %M: 2-digit minute (00-59)
* %S: 2-digit second (00-59)

## 6. Converting a string in a specific format to a datetime object

* from datetime import datetime

* Example with the standard date and time format
* date_str = '2023-02-28 14:30:00'
* date_format = '%Y-%m-%d %H:%M:%S'

* date_obj = datetime.strptime(date_str, date_format)
* print(date_obj)

* Example with a different format

* date_str = '02/28/2023 02:30 PM'
* date_format = '%m/%d/%Y %I:%M %p'

* date_obj = datetime.strptime(date_str, date_format)
* print(date_obj)

## 7. Converting a string with timezone information to a datetime object

* from datetime import datetime

* date_str = '2023-02-28 14:30:00+05:30'
* date_format = '%Y-%m-%d %H:%M:%S%z'

* date_obj = datetime.strptime(date_str, date_format)
* print(date_obj)


