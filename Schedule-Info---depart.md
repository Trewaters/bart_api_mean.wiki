Get trip based on departing time;
cmd = depart, key = API Key, 
orig = Abbreviation for originating station, 
dest = Abbreviation for destination station, 
time = (optional) "h:mm+am/pm" or "now" departure time, 
date = (optional) "mm/dd/yyy" or "now" or "today" date for trip, 
b  = (optional) "0 to 4" how many trips before the specified time should be returned?, 
a  = (optional) specify how many trips after the specified time should be returned, 
l  = (optional) show legend information "0" is no and "1" is yes;
Usage (http://api.bart.gov/api/sched.aspx?cmd=depart&orig=ASHB&dest=CIVC&date=now&key=MW9S-E7SL-26DU-VV8V&b=2&a=2&l=1)

fields in command "depart"
uri = URL,
origin = Origin Station Abbreviation, 
destination = Destination Station Abbreviation, 
sched_num = number,
schedule.date = "Jun 20, 2013", date,
schedule.time = "11:29 AM", time,
schedule.before = number,
schedule.after = number,

(schedule.request.trip.$ = {JSON})

schedule.request.trip.$.origin = station Abbreviation,
schedule.request.trip.$.destination = station abbreviation,
schedule.request.trip.$.fare = "3.85" dollar amount,
schedule.request.trip.$.origTimeMin = "9:05 AM" time,
schedule.request.trip.$.origTimeDate = "04/27/2016" date,
schedule.request.trip.$.destTimeMin = "9:37 AM" time,
schedule.request.trip.$.destTimeDate = '04/27/2016" date,
schedule.request.trip.$.clipper = "1.40" dollar amount,

(schedule.request.trip.leg = [ARRAY], amount of array items varies, count this)
(schedule.request.trip.leg.$ = {JSON})

schedule.request.trip.leg.$.order = number,
schedule.request.trip.leg.$.transfercode = ? text,
schedule.request.trip.leg.$.origin = station abbreviation,
schedule.request.trip.leg.$.destination = station abbreviation,
schedule.request.trip.leg.$.origTimeMin = "9:38 AM" time,
schedule.request.trip.leg.$.origTimeDate = "04/27/2016" date,
schedule.request.trip.leg.$.destTimeMin = "9:59 AM" time,
schedule.request.trip.leg.$.destTimeDate = "04/27/2016" date,
schedule.request.trip.leg.$.line = 'ROUTE 1' text,
schedule.request.trip.leg.$.bikeflag = number,
schedule.request.trip.leg.$.trainHeadStation = station abbreviation,
schedule.request.trip.leg.$.trainIdx = number

message.co2_emissions = text,
message.legend = text