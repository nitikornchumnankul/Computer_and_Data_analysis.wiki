# Basic Data Structures
```
Vector -- c(100,200,300)
List   -- list(x,y)
x [1]
  1 2 3 4 5
y [2]
  6 7 8 9 10
```
Matrix -- matrix(1:9, ncol = 3, byrow= T)
matrix(ค่า 1 ถึง 9,มี 3 คอลัมม์,)
```
 matrix(1:9,ncol=3,byrow =T)
     [,1] [,2] [,3]
[1,]    1    2    3
[2,]    4    5    6
[3,]    7    8    9
 matrix(1:9,ncol=3)
     [,1] [,2] [,3]
[1,]    1    4    7
[2,]    2    5    8
[3,]    3    6    9
```
```
[] if condition
set.seed() คือ
```
rnorm()

subset by position
```
 x <- 1:20
 print(x)
 [1]  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15 16 17 18 19 20
 x[c(1:2,16)]
[1]  1  2 16
 x[c(1:2,12,18:20)]
[1]  1  2 12 18 19 20

```
```
library(tidyverse)
glimpse()        
dim()            
head()           
tail()           
summary()        
nrow()           
ncol()           
names()
mean()
median()
sd()
sum()
table()
complete.cases()
drop_na()
```







