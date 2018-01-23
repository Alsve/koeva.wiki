## Introduction

The primary goal of this feature is to hold session state of koeva program holding defects value of each defects type in an array of double contained in _koeva_session_ struct. Variable struct _koeva_session_ will hold several variables such as total_beans; beans that have been processed, and defects_array that hold total value of each defect produced by analysis.

### Usage

 Include the header to your file and compile this feature as a static or dynamic library. See C documentation for documentation of compiling c program. 

### Include
 * #include <stdlib.h>
 * #include <errno.h>
 * #include <koeva-util-debug.h>
 * #include <kvsession.h>

### Basic data structure
 * **enum SNI_1_2907_2008_DEFECTS** [Alias : koeva_defect_list]

   This enumeration variable come with _SNI_1_2907_2008_DEFECTS_VALUE_ for each of respective defects value 
   represented by this variable. The value are following:
    1.  **D_HITAM**
    2.  **D_HITAM_SEBAGIAN**
    3.  **D_HITAM_PECAH**
    4.  **D_GELONDONG**
    5.  **D_COKLAT**
    6.  **D_KULIT_BESAR**
    7.  **D_KULIT_SEDANG**
    8.  **D_KULIT_KECIL**
    9.  **D_TANDUK**
    10. **D_TANDUK_BESAR**
    11. **D_TANDUK_SEDANG**
    12. **D_TANDUK_KECIL**
    13. **D_PECAH**
    14. **D_MUDA**
    15. **D_BERLUBANG_SATU**
    16. **D_BERLUBANG_BANYAK**
    17. **D_BERTUTUL**
    18. **D_RANTING_TANAH_BATU_BESAR**
    19. **D_RANTING_TANAH_BATU_SEDANG**
    20. **D_RANTING_TANAH_BATU_KECIL**
    21. **KOPI_BAGUS**

 * **const double SNI_1_2907_2008_DEFECTS_VALUE[]**

    This defect value of arabican Green Bean Coffee(GBC) which is based SNI 1-2907-2008, The usage of this variable is indexed by enum variable _SNI_1_2907_2008_DEFECTS_. See [here](http://disbun.sulselprov.go.id/files_download/SNI_2907-2008_Biji_Kopi.pdf) for detailed explanation about grade classification defects value.

 * **struct koeva_session**

    This structure hold session variable such defects value array and total GBC that have been processed by the program.

    1.  _unsigned int total_beans_

        This variable holds amount number of total_beans that have been processed, this variable is set manually by the users.

    2.  _unsigned double defects_array[KOPI_BAGUS]_

        This variable holds total defects value of each defect represented by enum _SNI_1_2907_2008_DEFECTS_

    3.  _void (*add_defects)(struct koeva_session *this, koeva_defect_list value)_

        This function that add defects to the session.

    4.  _int (*what_grade)(struct koeva_session *this)_

        This function return grade number based on total defects value contained in the _defects_array_ variable and based on SNI 1-2907-2008.

 * **struct koeva_session * koeva_session_new()**

   This functor return allocated memory of keova_session and asign it to left-value variable.

 * **void koeva_session_destroy(struct koeva_session\*)**

   This functor freed memory allocated by koeva_session

### Example
   See simple example [here](https://github.com/Alsve/koeva/blob/master/test-basic-structure/libkoeva-test.c).