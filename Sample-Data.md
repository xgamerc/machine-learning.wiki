## Linear Regression Data
```cpp
#define PARAMS 2
float data_set [][PARAMS+1] = {
    {0, 0.05, 0}, 
    {1, 0.05, 2}, 
    {2, 0.05, 4}, 
    {3, 0.05, 6}, 
    {4, 0.05, 8}
};
#define data_size sizeof(data_set) / sizeof(data_set[0])
```

```cpp
#define PARAMS 4
float data_set [][PARAMS+1] = {
  //    0            1          2            3      = EXPECTED OUTPUT
  { 2.f / 12.f,    0.30,    1.f / 5.f,   3.f / 8.f,     5.0 / 27.0     },
  { 4.f / 12.f,    0.35,    2.f / 5.f,   4.f / 8.f,     8.5 / 27.5     },
  { 6.f / 12.f,    0.40,    2.f / 5.f,   5.f / 8.f,    12.0 / 27.0     },
  { 8.f / 12.f,    0.45,    3.f / 5.f,   6.f / 8.f,    16.0 / 27.0     },
  {10.f / 12.f,    0.50,    4.f / 5.f,   7.f / 8.f,    21.0 / 27.0     },
  {12.f / 12.f,    0.55,    5.f / 5.f,   8.f / 8.f,    27.0 / 27.0     }
};
};
#define data_size sizeof(data_set) / sizeof(data_set[0])
```