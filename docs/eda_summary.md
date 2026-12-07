### 주요 지표 기술통계 (전처리 후)

|                  |   mean |   std |   min |    50% |    max |
|:-----------------|-------:|------:|------:|-------:|-------:|
| possession       |  50    |  5.31 | 22    |  50    |  78    |
| shoot_total      |   6.25 |  2.59 |  0    |   6    |  20    |
| shoot_effective  |   4.88 |  2.21 |  0    |   5    |  16    |
| pass_try         | 106.23 | 21.86 | 37    | 104    | 228    |
| pass_rate        |   0.88 |  0.04 |  0.71 |   0.88 |   0.99 |
| through_pass_try |  16.08 |  7.09 |  0    |  15    |  65    |
| tackle_try       |  15.11 |  5.97 |  1    |  15    |  48    |
| goals_for        |   2.74 |  1.5  |  0    |   3    |  10    |
| goals_against    |   2.74 |  1.5  |  0    |   3    |  10    |

### 원본 결측치

|                      |   결측 건수 |
|:---------------------|--------:|
| division             |   10453 |
| division_name        |   10453 |
| controller           |     377 |
| goals_for            |     377 |
| goals_against        |     377 |
| possession           |     377 |
| average_rating       |     377 |
| foul                 |     377 |
| yellow_cards         |     377 |
| red_cards            |     377 |
| corner_kick          |     377 |
| offside              |     377 |
| dribble              |     377 |
| shoot_total          |     377 |
| shoot_effective      |     377 |
| shoot_in_penalty     |     377 |
| shoot_out_penalty    |     377 |
| shoot_heading        |     377 |
| pass_try             |     377 |
| pass_success         |     377 |
| short_pass_try       |     377 |
| short_pass_success   |     377 |
| long_pass_try        |     377 |
| long_pass_success    |     377 |
| through_pass_try     |     377 |
| through_pass_success |     377 |
| tackle_try           |     377 |
| tackle_success       |     377 |
| block_try            |     377 |
| block_success        |     377 |
| opp_shoot_total      |     377 |
| opp_shoot_effective  |     377 |

### 승리와 상관이 큰 지표 상위 5개

|                     |   |상관계수| |
|:--------------------|---------:|
| shoot_effective     |    0.418 |
| opp_shoot_effective |    0.418 |
| shoot_total         |    0.358 |
| opp_shoot_total     |    0.358 |
| possession          |    0.292 |

### 슈팅 거리별 골 성공률

| dist_bin    |   골 성공률(%) |   슈팅 수 |
|:------------|-----------:|-------:|
| (0.0, 0.05] |       84.7 |    811 |
| (0.05, 0.1] |       63.8 |  21357 |
| (0.1, 0.15] |       51.1 |  44715 |
| (0.15, 0.2] |       33.8 |  33771 |
| (0.2, 0.3]  |       20.2 |  13811 |
| (0.3, 1.5]  |        4.8 |   3100 |
