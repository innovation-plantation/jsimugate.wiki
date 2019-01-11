![image](https://user-images.githubusercontent.com/26174810/50952987-201c9d80-1456-11e9-9162-08ed848beab0.png)
Here's the simulator that I put together over the last two of weeks, ready to use.

It uses std_logic values, plus weaker than weak Yes/No/Maybe values.

|         | Strong | Weak | Weaker | No signal |
| ------- | ------ | ---- | ------ | --------- |
| High    | 1      | H    | Y      |           |
| Unknown | X      | W    | M      | Z         |
| Low     | 0      | L    | N      |           |