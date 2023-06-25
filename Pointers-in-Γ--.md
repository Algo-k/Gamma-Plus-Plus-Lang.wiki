# Pointers in Γ++
Gamma++ language is designed to be close to C and C++. This language similar to C and C++ use pointers but try to minimize unsafe memory management problems. There is no built-in garbage collector and if it is needed should be a design pattern or library.<br/>
In gamma there exist several types of pointers. Gamma uses a wide range of operators for pointers because pointers are important in this language.
## Barrower Pointer *
This type of pointer is called barrower pointer or row pointer. They are normal pointers in C++ language.
Following code defines a barrower pointer to a 32 bit integer.
> *int bp;
## Owner Pointer ^
This type of pointer is called owner pointer. They are equivalent to std::uniqueptr<> in C++ langauge.
They are owner of memory they are pointing to. Thus when an owner pointer is deleted ( For example block ended or object disposed ) its memory is released.
Following code defines an owner pointer to a 32 bit integer.
> ^int op;
## Composite Pointer #
This type of pointer is called composite pointer because it can be owner or barrower. In fact pointer itself specify type of its behavior.
This is obvious that barrower pointers are lighter than owner pointers and owner pointers are lighter then composite pointers.<br/>
If right site of this pointer be barrower then this pointer assigns simply as other barrower.
But if right site of this pointer be owner two scenario may happens. 1- first pointer loss ownership and second ( composite ) pointer earn ownership.
2- First pointer stay owner and second ( composite ) pointer become barrower. In this case we should use postfix tilde ( ~ ) ( Barrow Operator ) after name of first ( right side ) pointer.
Following code defines a composite pointer to a 32 bit integer.
> #int cp;<br/>

In following code cp become barrower of the memory that bp is its barrower:
> cp = bp;<br/>

In following code ownership of memory is transferred from op to cp.
> cp = op;<br/>

In following code cp becomes barrower of the memory that op owns it.
> cp = op~;

## Share Owner pointer (^)
This pointer is equivalent to std::shareptr< > in C++. These type of pointers can share ownership means several share owner pointer may owns one memory.
Memory is released when all pointer loss ownership.
Following code defines a share owner pointer to a 32 bit integer.
> (^)int sop;

## Share Composite pointer (#)
Similar to share owner pointer, These type of pointers can share ownership of a memory also similar to composite pointer they can be only barrower.
Following code defines a share composite pointer to a 32 bit integer.
> (#)int scp;

## Pointer to Member .*
Pointer to member, point to a member in an object. Whereas object itself is owner of its members, this type of pointer is always barrower.<br/>
Following example shows usage of this type of pointer.
>class Example<br/>
{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;int value;<br/>
}<br/>
void main()<br/>
{<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Example example;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;Example.*int pv;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;pv = Example.&value;<br/>
&nbsp;&nbsp;&nbsp;&nbsp;example.*pv = 5;<br/>
}<br/>





