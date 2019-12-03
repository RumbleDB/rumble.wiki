## Params-To-RumbleML:
| SparkML Class         | Rumble Item                     |
| --------------------- | ------------------------------- |
| BooleanParam          | BooleanItem                     |
| DoubleArrayArrayParam | array\[array\[DoubleItem*\]\]   |
| DoubleArrayParam      | array\[DoubleItem*\]            |
| DoubleParam           | DoubleItem                      |
| FloatParam            | DoubleItem                      |
| IntArrayParam         | array\[IntItem\]                |
| IntParam              | IntItem                         |
| LongParam             | DoubleItem                      |
| StringArrayParam      | array\[StringItem\]             |


| SparkML Class         | Rumble Item                       | Comment |
| --------------------- | --------------------------------- | ------- |
| ParamMap              | ObjectItem*/array\[objectItem\]   | paramMap is a sequence of paramPairs |
| ParamPair             | ObjectItem                        | (param-value) pairs of type (param<T>, <T>)
| Param<T>              | ObjectItem/StringItem             | name of param given as string can be used to lookup the param from the estimator/transformer. This info can also be kept in an object |
| Matrix                | array\[array\[DoubleItem*\]\]     | |
| Vector                | array\[DoubleItem*\]              | |
| Classifier            | StringItem                        | name of param given as string can be used to lookup the Classifier |
| Estimator             | StringItem                        | name of param given as string can be used to lookup the Estimator |
| Evaluator             | StringItem                        | |
| ParamMap              | array\[array\[ObjectItem\]\]      | |
