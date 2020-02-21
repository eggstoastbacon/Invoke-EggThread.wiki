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
`Invoke-Parallel -InputObject $items -scriptBlock $scriptblock -throttlelimit 16`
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
`Invoke-Parallel -InputObject $items -scriptBlock $scriptblock -throttlelimit 16`
`$jobTimer.Stop()`
`#Inform the user that the job is done and display elapsed time.  `
`Write-Host ("All jobs are done. Time elapsed: " + $jobTimer.elapsed)`

**Results (Lower is better, each bar represents 2 seconds.):**

> #32 Workers, Time elapsed: 00:02:02.7450608

> |||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

> #16 Workers, Time elapsed: 00:02:04.9555222

> ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||






