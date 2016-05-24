|           Method       | returns immediatly when ...           | 
|------------------------|---------------------------------------|
|never().within(50)      | a matching call was detected, the verification fail          |
|atLeast(int).within(50) | more matching calls than needed were detected, the test pass|
|atMost(int).within(50)  | more matching calls than expected were detected, the verification fail 
|only().within(50)       | more than one matching calls was detected, the verification fail |