##Weighted F1 score results:
![file](https://github.com/ai-se/e-disc/blob/master/Zhe/10-14/figure/Zhe_anime.png)

```
You are running: train_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf at 0x106bd0cf8>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          482 ,    0.46  ,  0.04 (    --*        |              ), 0.43,  0.46,  0.47
   2 ,          965 ,    0.53  ,  0.04 (           --* |              ), 0.51,  0.54,  0.55
   3 ,         1448 ,    0.57  ,  0.04 (              -|*             ), 0.56,  0.57,  0.59
   4 ,         1930 ,    0.60  ,  0.02 (               | -*           ), 0.59,  0.60,  0.62
   5 ,         2413 ,    0.63  ,  0.04 (               |   --*        ), 0.61,  0.63,  0.65
   6 ,         2896 ,    0.65  ,  0.02 (               |      -*      ), 0.64,  0.65,  0.67
   7 ,         3378 ,    0.67  ,  0.03 (               |       -*     ), 0.65,  0.67,  0.68
   8 ,         3861 ,    0.69  ,  0.03 (               |        --*   ), 0.67,  0.69,  0.70
   8 ,         4344 ,    0.69  ,  0.03 (               |         -*   ), 0.68,  0.69,  0.71
Time taken: 496.816034 secs
You are running: feature_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf at 0x106bd0cf8>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,           20 ,    0.12  ,  0.02 (-*             |              ), 0.11,  0.12,  0.14
   2 ,           40 ,    0.21  ,  0.02 (    -*         |              ), 0.19,  0.21,  0.21
   3 ,           80 ,    0.31  ,  0.03 (         *     |              ), 0.29,  0.31,  0.32
   4 ,          160 ,    0.40  ,  0.02 (             -*|              ), 0.39,  0.40,  0.41
   5 ,          320 ,    0.51  ,  0.02 (               |   *          ), 0.50,  0.51,  0.52
   6 ,          640 ,    0.60  ,  0.03 (               |      -*      ), 0.58,  0.60,  0.61
   7 ,         1280 ,    0.65  ,  0.03 (               |         -*   ), 0.63,  0.65,  0.66
   8 ,         2560 ,    0.69  ,  0.03 (               |           *  ), 0.68,  0.69,  0.70
   8 ,         5120 ,    0.70  ,  0.03 (               |           -* ), 0.69,  0.70,  0.72
Time taken: 424.293047 secs
You are running: train_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf at 0x106bd0cf8>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'no_smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          482 ,    0.51  ,  0.04 (   --*         |              ), 0.49,  0.51,  0.53
   2 ,          965 ,    0.58  ,  0.02 (           --* |              ), 0.57,  0.58,  0.59
   3 ,         1448 ,    0.62  ,  0.04 (               |-*            ), 0.60,  0.62,  0.64
   4 ,         1930 ,    0.66  ,  0.04 (               |   --*        ), 0.64,  0.66,  0.68
   4 ,         2413 ,    0.67  ,  0.03 (               |    --*       ), 0.65,  0.67,  0.68
   5 ,         2896 ,    0.68  ,  0.03 (               |     --*      ), 0.67,  0.68,  0.70
   5 ,         3378 ,    0.69  ,  0.03 (               |      --*     ), 0.68,  0.69,  0.71
   6 ,         4344 ,    0.72  ,  0.04 (               |        ---*  ), 0.69,  0.72,  0.73
   6 ,         3861 ,    0.72  ,  0.04 (               |       ----*  ), 0.68,  0.72,  0.72
Time taken: 123.616099 secs
You are running: feature_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf at 0x106bd0cf8>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'no_smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,           20 ,    0.33  ,  0.04 ( -*            |              ), 0.31,  0.33,  0.35
   2 ,           40 ,    0.37  ,  0.04 (   --*         |              ), 0.35,  0.37,  0.39
   3 ,           80 ,    0.42  ,  0.04 (       -*      |              ), 0.40,  0.42,  0.44
   4 ,          160 ,    0.51  ,  0.03 (             -*|              ), 0.50,  0.51,  0.53
   5 ,          320 ,    0.57  ,  0.03 (               | *            ), 0.56,  0.57,  0.59
   6 ,          640 ,    0.64  ,  0.03 (               |     -*       ), 0.63,  0.64,  0.66
   7 ,         1280 ,    0.68  ,  0.03 (               |        *     ), 0.67,  0.68,  0.69
   8 ,         2560 ,    0.70  ,  0.03 (               |         -*   ), 0.69,  0.70,  0.71
   8 ,         5120 ,    0.70  ,  0.03 (               |         -*   ), 0.69,  0.70,  0.72
Time taken: 140.596459 secs
You are running: train_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf_idf at 0x106bd0d70>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          482 ,    0.24  ,  0.02 (  -*           |              ), 0.22,  0.24,  0.25
   2 ,          965 ,    0.32  ,  0.03 (        --*    |              ), 0.30,  0.32,  0.32
   3 ,         1448 ,    0.36  ,  0.03 (            -* |              ), 0.35,  0.37,  0.38
   4 ,         1930 ,    0.39  ,  0.03 (               *              ), 0.38,  0.39,  0.41
   5 ,         2413 ,    0.43  ,  0.04 (               |--*           ), 0.40,  0.43,  0.44
   6 ,         2896 ,    0.45  ,  0.03 (               |   -*         ), 0.43,  0.45,  0.46
   7 ,         3378 ,    0.47  ,  0.03 (               |    --*       ), 0.45,  0.47,  0.48
   8 ,         3861 ,    0.49  ,  0.03 (               |      -*      ), 0.47,  0.49,  0.50
   9 ,         4344 ,    0.51  ,  0.03 (               |        -*    ), 0.50,  0.51,  0.53
Time taken: 469.195546 secs
You are running: feature_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf_idf at 0x106bd0d70>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,           20 ,    0.01  ,  0.00 (*              |              ), 0.01,  0.01,  0.01
   1 ,           40 ,    0.02  ,  0.01 (*              |              ), 0.02,  0.02,  0.03
   2 ,           80 ,    0.04  ,  0.01 ( -*            |              ), 0.04,  0.04,  0.05
   3 ,          160 ,    0.11  ,  0.02 (     *         |              ), 0.10,  0.11,  0.12
   4 ,          320 ,    0.23  ,  0.03 (            *  |              ), 0.23,  0.23,  0.25
   5 ,          640 ,    0.32  ,  0.05 (               |-*            ), 0.30,  0.32,  0.35
   6 ,         1280 ,    0.41  ,  0.02 (               |     -*       ), 0.40,  0.41,  0.42
   7 ,         2560 ,    0.47  ,  0.03 (               |        -*    ), 0.45,  0.47,  0.48
   8 ,         5120 ,    0.48  ,  0.04 (               |         -*   ), 0.47,  0.49,  0.50
Time taken: 389.030501 secs
You are running: train_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf_idf at 0x106bd0d70>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'no_smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          482 ,    0.26  ,  0.04 (   --*         |              ), 0.24,  0.26,  0.28
   2 ,          965 ,    0.29  ,  0.02 (         --*   |              ), 0.29,  0.29,  0.31
   3 ,         1448 ,    0.32  ,  0.03 (           ---*|              ), 0.30,  0.32,  0.33
   4 ,         1930 ,    0.34  ,  0.02 (               |-*            ), 0.32,  0.34,  0.34
   4 ,         2413 ,    0.34  ,  0.02 (               |--*           ), 0.33,  0.34,  0.36
   5 ,         3378 ,    0.36  ,  0.03 (               |  -*          ), 0.34,  0.36,  0.37
   5 ,         2896 ,    0.36  ,  0.03 (               | ---*         ), 0.34,  0.36,  0.37
   5 ,         3861 ,    0.37  ,  0.03 (               |   ---*       ), 0.36,  0.37,  0.38
   5 ,         4344 ,    0.38  ,  0.04 (               |   ---*       ), 0.36,  0.38,  0.40
Time taken: 111.590612 secs
You are running: feature_num_change
Arguments were: (), {'neighbors': 5, 'repeats': 30, 'filepath': '../data/', 'filetype': '.txt', 'feature': <function tf_idf at 0x106bd0d70>, 'filename': 'anime', 'n_range': 9, 'thres': 20, 'issmote': 'no_smote', 'norm': <function l2normalize at 0x106bd0de8>}

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,           20 ,    0.17  ,  0.03 (  -*           |              ), 0.16,  0.17,  0.18
   2 ,           40 ,    0.18  ,  0.02 (    -*         |              ), 0.18,  0.18,  0.19
   3 ,           80 ,    0.21  ,  0.02 (       *       |              ), 0.20,  0.21,  0.23
   4 ,          160 ,    0.24  ,  0.02 (          -*   |              ), 0.23,  0.24,  0.26
   5 ,          320 ,    0.28  ,  0.04 (            --*|              ), 0.25,  0.28,  0.29
   5 ,          640 ,    0.29  ,  0.03 (             --*              ), 0.27,  0.29,  0.29
   6 ,         1280 ,    0.30  ,  0.03 (               |-*            ), 0.29,  0.30,  0.32
   7 ,         2560 ,    0.32  ,  0.03 (               | --*          ), 0.30,  0.32,  0.34
   8 ,         5120 ,    0.39  ,  0.03 (               |        --*   ), 0.37,  0.39,  0.40
Time taken: 107.407777 secs
```