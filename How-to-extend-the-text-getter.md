The text getter can handle OTR-based and T100-based exceptions, which should be enough for most cases. If you should ever have to deal with an exception, that can not be handled by the default implementations, you can enhance the solution by additional text extractors.

# Creating a new text extractor
The class definition of a new text extractor should look like this:
```ABAP
CLASS zcl_my_text_extractor DEFINITION FINAL CREATE PUBLIC.
  PUBLIC SECTION.
    INTERFACES: /usi/if_exception_text.
 
    METHODS constructor
      IMPORTING
        !i_exception TYPE REF TO cx_root.
 
  PRIVATE SECTION.
    DATA: exception_text TYPE symsg.
 
ENDCLASS.
```

The implementation part should look like this:
```ABAP
CLASS zcl_my_text_extractor IMPLEMENTATION.
  METHOD constructor.
    " It is recommended to fill a private attribute (e.g. exception_text)
    " here and to make get_text_as_symsg return that private attribute.
    "
    " This avoids extracting the text multiple times if somebody should
    " call get_text_as_symsg( ) more than once.
  ENDMETHOD.
 
  METHOD /usi/if_exception_text~get_text_as_symsg.
    r_result = exception_text.
  ENDMETHOD.
ENDCLASS.
```
**IMPORTANT**: The instance creation must be public and the declaration of the constructor must look **exactly** like in the example. Otherwise the class will be ignored!

# Customizing
The text extractors need to be maintained in table /USI/EXCEPT_TEXT via SM30.

When searching for the most appropriate text extractor class, the customizing will be evaluated, as follows:
1. A dedicated entry for the exception class to be processed has the highest priority
2. Entries for non-inherited interfaces have the second highest priority (if your exception class inherits from CX_STATIC_CHECK and implements IF_T100_MESSAGE, then the new interface would be more important than the superclass)
3. If number 1 and 2 do not apply, the text extractor will be inherited from the superclass
4. Invalid text extractors will be ignored (Entering CL_GUI_ALV_GRID as a text getter will have no effect)