# Invoke-Parallel
* Tested 32(max) and 16 workers.

**Test Code: Create 5000 Files:**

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

