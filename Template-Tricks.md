## print_array
```cpp
template <typename T>
void print_array(T* array, size_t size, const char* print_type, char element_prefix = ' ') {
  char format[15] = "\t%c%zu: ";
  sprintf(&format[8], "%s\n", print_type);
  for (size_t i = 0; i < size; ++i) {
    printf(format, element_prefix, i, array[i]);
  }
}
```