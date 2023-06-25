# Γ++ Data Types

In Gamma++ there are several primary data types and primary interfaces. Primary data types also are known as built-in data types and primary interfaces also are known as built-in interfaces. All primary data types and primary interfaces are seen in this picture:
![Data Types](https://raw.githubusercontent.com/wiki/Algo-k/Gamma-Plus-Plus-Lang/Image/DataTypes.jpg)

## Primary Interfaces:

Primary interfaces are built-in interfaces that doesn't exist in reality. As you can not create pointer to them. They only use to specify type of generics in generic programming and some built in features in gamma syntax.

## **ical**
Every primary type or user defined type ( like a class ) that implement this interface is "Calculatable".

## **inum**
Inherited from ical and every primary type or user defined type ( like a class ) that implement this interface is a "Number".

## **iint**
Inherited from inum and every primary type or user defined type ( like a class ) that implement this interface is a "Integer Number".

## **int & int(x)**
These are primary types that implement iint the number (x) is size in bit they are int8, int16, int32, int64 and int128. int is equivalent with int32.

## **iuint**
Inherited from inum and every primary type or user defined type ( like a class ) that implement this interface is a "Unsinged Integer Number".

## **uint & uint(x)**
These are primary types that implement iuint the number (x) is size in bit they are uint8, uint16, uint32, uint64 and uint128. uint is equivalent with uint32.

## **ifloat**
Inherited from inum and every primary type or user defined type ( like a class ) that implement this interface is a "Floating Point Number".

## **float & float(x)**
These are primary types that implement ifloat the number (x) is size in bit they are float32 and float64. float is equivalent with float32.

## **bool**
Is Boolean type and its value always is true or false.

## **ichar**
Is primary interface for character types.

## **char**
Is primary type for one byte ASCII characters and implements ichar.

## **wchar**
Is primary type for two byte UNICODE characters and implements ichar.

## **istring**
Is primary interface for string types.

## **iiter**
Is primary interface for iterable types. It is used in foreach loops.

## **ienum**
Is primary interface for enumerable types. It is used in generics.

## **ifunc**
Is primary interface for function signatures. It is used in generics.

## **iclass**
Is primary interface for classes. It is used in generics.



 