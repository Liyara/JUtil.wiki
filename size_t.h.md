Defines size_t, the unsigned integer type used by jutil.

a size_t is defined as ```unsigned``` when below c++ version 11. Otherwise, it is defined as ```decltype(alignof(char))```