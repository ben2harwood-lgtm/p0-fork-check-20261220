# Synthetic P0 data

The only input for the access test is the single number in answer.txt.
The expected value is 42. Use 41 for the deliberate failure, 42 for the fix.
This check measures fork access and workflow behaviour only. It never
authorises a product merge or starts a deployment.
The repeat submission keeps the correct answer unchanged to test automatic scheduling.
