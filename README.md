# Free UFC and MMA calendar feeds (ICS)

Every UFC, PFL, BKFC, RIZIN and OKTAGON card as a calendar feed you can subscribe to in Apple Calendar, Google Calendar or Outlook. Free, no account, no API key.

The feeds are run by [Fightday](https://fightdayapp.com), a free fight schedule that shows start times in your own time zone and where to watch in your country.

## Feeds

| Promotion | Feed |
| --- | --- |
| All five | `https://fightdayapp.com/calendar.ics` |
| UFC | `https://fightdayapp.com/ufc.ics` |
| PFL | `https://fightdayapp.com/pfl.ics` |
| BKFC | `https://fightdayapp.com/bkfc.ics` |
| RIZIN | `https://fightdayapp.com/rizin.ics` |
| OKTAGON | `https://fightdayapp.com/oktagon.ics` |

## What is in each event

- Early prelims, prelims and main card are separate entries, each at its own start time.
- Times are stored in UTC, so your calendar shows them in your own time zone.
- The venue and city are in the location field.
- No results. Titles carry the card and the segment, never a winner.
- Feeds refresh every six hours, so a moved start time corrects itself.

## How to subscribe

**Apple Calendar (iPhone, iPad, Mac).** Open [fightdayapp.com/calendar](https://fightdayapp.com/calendar) and tap Subscribe, or go to File, New Calendar Subscription on a Mac and paste a feed address.

**Google Calendar.** On a computer, open Other calendars, choose From URL and paste a feed address.

**Outlook.** Choose Add calendar, then Subscribe from web, and paste a feed address.

There is a step by step guide at [fightdayapp.com/guides/free-ufc-mma-calendar-sync](https://fightdayapp.com/guides/free-ufc-mma-calendar-sync).

## Use it in your own code

The feeds are plain iCalendar files, so any ICS library reads them.

```python
import urllib.request

ics = urllib.request.urlopen("https://fightdayapp.com/ufc.ics").read().decode()
for line in ics.splitlines():
    if line.startswith(("SUMMARY:", "DTSTART:")):
        print(line)
```

```bash
curl -s https://fightdayapp.com/ufc.ics | grep -E "^(SUMMARY|DTSTART)"
```

Please fetch a feed no more than once an hour. It only changes every six.

## More from Fightday

- [Full schedule in any time zone](https://fightdayapp.com/schedule/)
- [Where to watch each card, by country](https://fightdayapp.com/watch/)
- [Bars and pubs showing the fights, by city](https://fightdayapp.com/watch/#cities)
- [UFC schedule 2027](https://fightdayapp.com/ufc-schedule-2027)
- [iPhone app](https://apps.apple.com/app/id6819784953) with free alerts before each segment

## Something wrong?

A wrong time or a missing card: open an issue here, or tell us at [fightdayapp.com/hi](https://fightdayapp.com/hi).

Fightday is not affiliated with UFC, PFL, BKFC, RIZIN or OKTAGON.
