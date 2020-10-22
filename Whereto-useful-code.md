## GDD

From Ailene
`#specify the temperature threshold etc for forcing sum calculation (this is from a recent paper- happy to send a long the ):`

`force = ifelse(daily_temp>5, 28.4/(1+exp(-.185*(daily_temp-18.4))),0)`

`#add up all the forcing       `

`forcesum <- sapply(1:ncol(force), function(x) (cumsum(force[1:nrow(force),x])))`

The full code is [here](https://github.com/scelmendorf/wood_formation_phenology/blob/master/scripts/gddsims_huang.R) if you’re interested.

From Mira:

Here's the GDD code I adapted for winegrapes from Cat's code.

`# GDD for vassal - GDD base temp = 10`
`vas$gddbase <- ifelse(vas$mean_temp >=10, vas$mean_temp-10, 0)`
`vas$gdd <- ave(vas$gddbase, vas$year, FUN=cumsum)`