# TODO 12 · Test Log and Reflection

Name: Nomer James Cruz  Section: COM242  Date: 12/11/2026

Device or emulator used (name and API level): Pixel 9 Pro / API 36
Does it have a map app? (yes / no / tested both): Yes

## Self-check result

LabSelfCheckTest: 8 / 8 passed. If any failed, write the test name and what you think caused it:

## Manual tests

| # | Test         | Input or change                              | Expected result                                                     | Actual result                                                      | Pass?  |
|---|--------------|----------------------------------------------|---------------------------------------------------------------------|--------------------------------------------------------------------|--------|
| 1 | Valid input  | Campus Tech Expo, 40                         | Details: Campus Tech Expo · Seats: 40 · National University Manila  | Details: Campus Tech Expo · Seats: 40 · National University Manila | Passed | 
| 2 | Zero seats   | Campus Tech Expo, 0                          | Seats: 0                                                            | Seats: 0                                                           | Passed |
| 3 | Blank title  | (spaces), 40                                 | Error on title, stays on form                                       | Error on title, stays on form                                      | Passed |
| 4 | Blank seats  | Campus Tech Expo, (blank)                    | Error on seats, stays on form                                       | Error on seats, stays on form                                      | Passed |
| 5 | Too large    | Campus Tech Expo, 2147483648                 | Error on seats, stays on form                                       | Error on seats, stays on form                                      | Passed |
| 6 | Missing data | SEATS and VENUE putExtra lines commented out | Seats unavailable · Venue unavailable · map button disabled         | Seats unavailable · Venue unavailable · map button disabled        | Passed |
| 7 | Map handoff  | Tap Open venue in Maps                       | Map app opens, or "No map app available." and the screen stays open | Map app opens                                                      | Passed |

Screenshots attached (file names): intent screenshots

![Test 1](<intent_screenshots/test1.png>)
![Test 2](<intent_screenshots/test2.png>)
![Test 3](<intent_screenshots/test3.png>)
![Test 4](<intent_screenshots/test4.png>)
![Test 5](<intent_screenshots/test5.png>)
![Test 6](<intent_screenshots/test6.png>)
![Test 7](<intent_screenshots/test7.png>)


## Reflection (3–5 sentences)

Explain:
1. Why does opening Event Details use an **explicit** Intent?
2. Why does opening the venue use an **implicit** Intent?
3. How does the receiver tell **0 seats** apart from **missing** seat data?

> 1. Opening Event Details uses an explicit Intent because MainActivity is navigating directly to a known screen inside this app (EventDetailsActivity.class) and passing typed extras to it.
>
> 2. Opening the venue uses an implicit Intent ACTION_VIEW with a geo: URI so Android can delegate the request to whichever map app is installed on the device.
>
> 3. The receiver tells 0 seats apart from missing data by reading the extra with -1 as the default, treating 0 as a valid count and negative values as missing.