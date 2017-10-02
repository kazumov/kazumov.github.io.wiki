### Example:
Source: [Inheritance and Static Components](https://help.sap.com/doc/abapdocu_750_index_htm/7.50/en-US/abeninheritance_statical.htm)
```abap
CLASS c1 DEFINITION. 
  PUBLIC SECTION. 
    CLASS-DATA     a1 TYPE string. 
    CLASS-METHODS: class_constructor, 
                   m1 RETURNING value(r1) LIKE a1. 
ENDCLASS. 

CLASS c1 IMPLEMENTATION. 
  METHOD class_constructor. 
    a1 = 'c1'. 
  ENDMETHOD. 
  METHOD m1. 
    r1 = a1. 
  ENDMETHOD. 
ENDCLASS. 

CLASS c2 DEFINITION INHERITING FROM c1. 
  PUBLIC SECTION. 
    CLASS-METHODS class_constructor. 
ENDCLASS. 

CLASS c2 IMPLEMENTATION. 
  METHOD class_constructor. 
    a1 = 'c2'. 
  ENDMETHOD. 
ENDCLASS. 

DATA v1 TYPE string. 

START-OF-SELECTION. 
  v1 = c2=>m1( ).
```
