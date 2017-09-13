##  Install Java

Open windows PowerShell and type:

    `java -version`


If the message is similar to this one:

    java version "1.8.0_144"
    Java(TM) SE Runtime Environment (build 1.8.0_144-b01)
    Java HotSpot(TM) 64-Bit Server VM (build 25.144-b01, mixed mode)

## Get latest release
    
   Page -> [Last Release]( https://github.com/BrianTessele/Teste-S2B/releases)

and download de last release

## Run

    java -cp sum-<RELEASE NUMBER>-SNAPSHOT.jar s2b.tst.sum.App

## Input test cases

### Test Case 001
| Action  | Expected |
| ------------- | ------------- |
| Type '0' in field A  |   |
| Type '0' in field B  | A= 0,000000 B= 0,000000 Resposta= 0,000000  |

### Test Case 002
| Action  | Expected |
| ------------- | ------------- |
| Type '1' in field A  |   |
| Type '0' in field B  | A= 1,000000 B= 0,000000 Resposta= 0,000000  |

### Test Case 003
| Action  | Expected |
| ------------- | ------------- |
| Type '-10' in field A  |   |
| Type '0' in field B  | ERRO  |

### Test Case 004
| Action  | Expected |
| ------------- | ------------- |
| Type '0' in field A  |   |
| Type '-10' in field B  | ERRO  |


