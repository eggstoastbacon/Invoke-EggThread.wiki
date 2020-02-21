# Invoke-Parallel

> 32(max) and 16 workers.

**Test Code: Create 5,000 Files:**

Import-Module PSParallel -Force

`$items = (1..5000)`

`Remove-Item c:\temp\* -force`
`$scriptblock = {`
`foreach($item in $_){`
`$random = get-random`
`$random | out-file ("c:\temp\" + $random + "_ThreadJob" + ".txt") -append`
`}`
`}`

`$jobTimer = [system.diagnostics.stopwatch]::StartNew()`
`Invoke-Parallel -InputObject $items -scriptBlock $scriptblock -throttlelimit 32`
`$jobTimer.Stop()`
`#Inform the user that the job is done and display elapsed time.  `
`Write-Host ("All jobs are done. Time elapsed: " + $jobTimer.elapsed)`

**Results (Lower is better, each bar represents 2 seconds.):**

> #32 Workers, Time elapsed: 00:00:58.5369463

> |||||||||||||||||||||||||||||

> #16 Workers, Time elapsed: 00:00:57.1188956

> ||||||||||||||||||||||||||||

**Test Code: Create 10,000 Files:**

Import-Module PSParallel -Force

`$items = (1..10000)`

`Remove-Item c:\temp\* -force`
`$scriptblock = {`
`foreach($item in $_){`
`$random = get-random`
`$random | out-file ("c:\temp\" + $random + "_ThreadJob" + ".txt") -append`
`}`
`}`

`$jobTimer = [system.diagnostics.stopwatch]::StartNew()`
`Invoke-Parallel -InputObject $items -scriptBlock $scriptblock -throttlelimit 32`
`$jobTimer.Stop()`
`#Inform the user that the job is done and display elapsed time.  `
`Write-Host ("All jobs are done. Time elapsed: " + $jobTimer.elapsed)`

**Results (Lower is better, each bar represents 2 seconds.):**

> #32 Workers, Time elapsed: 00:02:02.7450608

> |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

> #16 Workers, Time elapsed: 00:02:04.9555222

> ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

**Test Code: 2,000 File Writes (Random Numbers)**

`Import-Module PSParallel -Force`

`$items = (1..2000)`

`Remove-Item c:\temp\* -force`
`$scriptblock = {`
`foreach($item in $_){`
`$random = get-random`
`$random | out-file ("c:\temp\" + "ParallelJob" + ".txt") -append`
`}`
`}`

`$jobTimer = [system.diagnostics.stopwatch]::StartNew()`
`Invoke-Parallel -InputObject $items -scriptBlock $scriptblock -throttlelimit 16`
`$jobTimer.Stop()`
`#Inform the user that the job is done and display elapsed time.  `
`Write-Host ("All jobs are done. Time elapsed: " + $jobTimer.elapsed) -ForegroundColor Cyan`

**Results (Lower is better, each bar represents 2 seconds.):**

> #32 Workers, Time elapsed: 00:02:02.7450608

> |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

> #16 Workers, Time elapsed: 00:02:04.9555222

> ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

# Invoke-EggJob

> 8 and 4 jobs

**Test Code: Create 5,000 Files:**

`Import-Module Invoke-EggJob -Force`
`Remove-Item c:\temp\* -force`
`$items = (1..5000)`

`$scriptblock = {`
`$random = get-random`
`out-file ("c:\temp\" + $random + "_EggJob" + ".txt") -append`
`}`

`Invoke-EggJob -jobs 8 -int_records $items -scriptBlock $scriptblock`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:00:36.3933616

> ||||||||||||||||||

> #4 Jobs, Time elapsed: 00:00:27.9047694

> |||||||||||||

**Test Code: Create 10,000 Files:**

`Import-Module Invoke-EggJob -Force`
`Remove-Item c:\temp\* -force`
`$items = (1..10000)`

`$scriptblock = {`
`$random = get-random`
`out-file ("c:\temp\" + $random + "_EggJob" + ".txt") -append`
`}`

`Invoke-EggJob -jobs 8 -int_records $items -scriptBlock $scriptblock`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:01:12.5607918

> ||||||||||||||||||||||||||||||||||||

> #4 Jobs, Time elapsed: 00:01:02.8271033

> ||||||||||||||||||||||||||||||||

**Test Code: 2,000 File Writes (Random Numbers)**

`Import-Module Invoke-EggJob -Force`
`Remove-Item c:\temp\* -force`
`$items = (1..2000)`

`$scriptblock = {`
`$random = get-random`
`$random | out-file ("c:\temp\" + $x + "_EggJob" + ".txt") -append`
`}`

`Invoke-EggJob -jobs 2 -int_records $items -scriptBlock $scriptblock`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:00:11.1699200

> ||||||||||||||||||||||||||||||||||||

> #4 Jobs, Time elapsed: 00:00:09.8126636

> ||||||||||||||||||||||||||||||||

# Invoke-EggThread

> 8 and 4 jobs, with 8 and 4 threads.

**Test Code: Create 5,000 Files:**

`Import-Module Invoke-EggThread -Force`

`Remove-Item c:\temp\* -force`
`$items = (1..5000)`

`$scriptblock = {`
`$random = get-random`
`out-file ("c:\temp\" + $random + "_ThreadJob" + ".txt") -append`
`}`

`Invoke-EggThread -jobs 8 -int_records $items -scriptBlock $scriptblock -throttle 8`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:00:30.4060871

> |||||||||||||||

> #4 Jobs, Time elapsed: 00:00:27.1533659

> |||||||||||||

**Test Code: Create 10,000 Files:**

`Import-Module Invoke-EggThread -Force`

`Remove-Item c:\temp\* -force`
`$items = (1..10000)`

`$scriptblock = {`
`$random = get-random`
`out-file ("c:\temp\" + $random + "_ThreadJob" + ".txt") -append`
`}`

`Invoke-EggThread -jobs 8 -int_records $items -scriptBlock $scriptblock -throttle 8`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:00:50.9325940

> |||||||||||||||||||||||||

> #4 Jobs, Time elapsed: 00:00:55.0474113

> |||||||||||||||||||||||||||

**Test Code: 2,000 File Writes (Random Numbers)**

`Import-Module Invoke-EggThread -Force`

`Remove-Item c:\temp\* -force`
`$items = (1..2000)`

`$scriptblock = {`
`$random = get-random`
`$random | out-file ("c:\temp\" + $x + "_ThreadJob" + ".txt") -append`
`}`

`Invoke-EggThread -jobs 8 -int_records $items -scriptBlock $scriptblock -throttle 18`

**Results (Lower is better, each bar represents 2 seconds.):**

> #8 Jobs, Time elapsed: 00:00:09.9332187

> ||||

> #4 Jobs, Time elapsed: 00:00:09.1440211

> ||||

