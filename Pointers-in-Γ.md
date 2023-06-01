# Pointers in Γ
Gamma++ language is designed to be close to C and C++. This language similar to C and C++ use pointers but try to minimize unsafe memory management problems. There is no built-in garbage collector and if it is needed should be a design pattern or library.<br/>
In gamma there exist several types of pointers.
## Barrower Pointer ** * **
This type of pointer is called barrower pointer or row pointer. They are normal pointers in C++ language.
Following code defines a barrower pointer to a 32 bit integer.
> *int bp;
## Owner Pointer ** ^ **
This type of pointer is called owner pointer. They are equivalent to std::uniqueptr<> in C++ langauge.
They are owner of memory they are pointing to. Thus when an owner pointer is deleted ( For example block ended or object disposed ) its memory is released.
Following code defines an owner pointer to a 32 bit integer.
> ^int op;
