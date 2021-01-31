# Progress bars
![](https://i.imgur.com/LcHp0Mx.png)

### Requirements:
- Have **[PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/)** installed.
- Have the **[Progress](https://github.com/PlaceholderAPI/PlaceholderAPI/wiki/Placeholders#progress)** extension installed.
***
###### I will not explain how to make your own progress bar. Instead, I will provide you with the link to the **[Progress wiki](https://github.com/aBooDyy/Progress-Expansion)** so you can learn to make your own.

### Important Notes:
- You can't use decimals.
- As long as you use percentages, the maximum should always be `100`.
- Placeholder (external) requirements require a different usage.
  - Explanation.
- Rankup requirements that require sub-requirements will need their sub-requirements specified.
  - Explanation.

The configuration below was used to produce [the first image on this page](#progress-bars).
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'money 5000'
    - 'xp-level 5'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- &d&l$%rankup_money_formatted% &c&l- &b[%progress_bar_{PERCENT_DONE money}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &c- &d&l%rankup_requirement_xp-level% &5&lXP levels &c&l- &b[%progress_bar_{PERCENT_DONE xp-level}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&r&c!
      &4&m+                                       +
```
### Progress bars with placeholders.
External requirements require a different approach.

`%progress_bar_{FreeRPG_globalLevel}_c:&d|_p:&d|_r:&3|_l:20_m:25000_fullbar:&a&lCompleted!%`

As you can see, instead of using the `{PERCENT_DONE <requirement>}`, you just use the actual placeholder but with `{}` instead of `%%`.  
Then for the `m:` (maximum) part of the Progress placeholder you put the same number you used for the placeholder requirement.

###### Example:
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'placeholder %FreeRPG_globalLevel% >= 25000'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- Global level of &d&l25K &c&l- &b[%progress_bar_{FreeRPG_globalLevel}_c:&d|_p:&d|_r:&3|_l:20_m:25000_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&c!
      &4&m+                                       +
```
### Progress bars with sub-requirements.
For requirements with sub-requirements simply specify in the Rankup placeholder itself like so:  

`%progress_bar_{PERCENT_DONE mob-kills#ENDER_DRAGON}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%`  

In this case, the requirement is to kill ender dragons. The amount doesn't matter as it is a percentage.  
###### Example:
```yaml
rankName:
  rank: 'currentRank'
  next: 'nextRank'
  requirements:
    - 'mob-kills ENDER_DRAGON 7'
  rankup:
    requirements-not-met: |-
      &4&m+                                       +
      &cYou need
      &c- &d&l7 &5&lEnderdragon kills &c&l- &b[%progress_bar_{PERCENT_DONE mob-kills#ENDER_DRAGON}_c:&d|_p:&d|_r:&3|_l:20_m:100_fullbar:&a&lCompleted!%&b]
      &cto rankup from &7&l%rankup_current_rank%&r&c to &e&l%rankup_next_rank%&c!
      &4&m+                                       +
```