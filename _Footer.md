T9PrGWAjpTD4Jqwy

To get a random prize use:
Select *
From prize
order by RAND()
limit 1;

For the stats use:
SELECT count(result)
FROM `game_history`
WHERE result='W';