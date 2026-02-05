## Sigmoid
```cpp
#include <math.h>
float sigmoidf(float x) {
  return 1 / (1+expf(-x));
}
```