## Dataset Choice

I chose the Steam Games dataset because I'm an active Steam user with a personal 
interest in gaming, making it easier to spot anomalies, validate results against 
real-world knowledge, and stay engaged throughout the analysis.

## Observations

Analysis of 122,611 Steam games revealed a non-linear relationship between price and player engagement. Premium games (>$30) show the highest average two-week playtime (796 minutes), suggesting players invest more time in games they paid more for. Surprisingly, free games rank second in playtime (334 minutes), likely due to F2P retention mechanics, while budget games ($0-$10) show the lowest engagement (130 minutes), consistent with impulse-purchase behavior. The dataset also contained a column misalignment bug where Positive and Negative review counts were swapped, highlighting the importance of validating third-party datasets against known ground truth before analysis. Given more time, I would segment playtime by genre to see whether RPGs and strategy games drive the Premium tier's high engagement numbers.