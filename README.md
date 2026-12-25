# bahn

Departures and trips by train, tram and bus in all of Germany, for small terminals. Made for a Nokia N900 with Linux, and it runs on any Linux with `bash`, `curl` and `jq`.

    bahn alexanderplatz               what leaves there
    bahn alex to potsdam hbf          trips, also: at 18:30   or   by 18:30 (arrive)
    bahn                              your last stops and trips, by number

`bahn near` and `bahn here to alex` find you by GPS, which only works on the N900.

The delay in minutes stands behind the time: green is on time, red is late, no color means timetable only.

## Data

Timetables and delays come from [Transitous](https://transitous.org), run by volunteers for open source, non-commercial programs. See its [usage policy](https://transitous.org/api/) and its [sources](https://transitous.org/sources/) with their licences. Places are from [OpenStreetMap](https://www.openstreetmap.org/copyright). If you change this program and pass it on, put your own contact in its `agent` line.

Questions and problems: open an issue here.
