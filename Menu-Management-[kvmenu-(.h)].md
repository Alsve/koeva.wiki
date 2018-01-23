## Introduction

The primary goal of this feature is to make abstraction of menu that will be used and printed through terminal or through LCD or custom io depending of implementation of `io_handler` that will pass as an argument of loop functor. Variable integer `selector` in the loop function is used to select string in `cursor->link_to` which will be used as key for querying hash table that will return the next menu.

Moreover, `struct koeva_menu_map_t` is an implementation of hash map table. Learning library of [_uthash.h_](https://troydhanson.github.io/uthash/userguide.html) is a prerequisite knowledge for doing any further modification.

### Include
 * #include <stdlib.h>
 * #include <string.h>
 * #include "koeva-util-debug.h"
 * #include <uthash.h>

### Basic data structure
 * **struct koeva_menu_map_t**

   This structure is a unit of menu, it is consist of:

    1.  _char id[11]_: hold id of menu, that will be queried during loop menu selection
    2.  _char menu_string[4][21]_: hold string that will be printed to LCD 4 x 20 [+1 for null character]
    3.  _char link_to[4][11]_: hold id for to other menu
    4.  _int (*pre_exec)(struct koeva_menu_map_t*)_: function pointer that will be executed before printing `menu_string`
    5.  _int (*exec)(struct koeva_menu_map_t*)_: function pointer that will be executed after printing `menu_string`

 * **struct koeva_menu_map_t \* koeva_menu_create(char \*id)**

   Allocation memory for koeva_menu_map_t and copy id string to id struct element.

 * **keova_menu_destroy(struct koeva_menu_map_t \*)**

   Macro free memory of menu.

 * **koeva_menu_set_link_to(struct koeva_menu_map_t, char link_to[4][11])**

   Set link_to, this variable link answer of user to next menu.

 * **int koeva_menu_loop_exec(struct koeva_menu_map_t \*menu_list, char \*start_id, int (\*io_handler)(struct koeva_menu_map_t \*, int \*selector))**

   Main function for iterating selecting menu, *menu_list is hash_table created by HASH_ADD_STR() from uthash.h

### Example

   See simple example [here](https://github.com/Alsve/koeva/blob/master/test-basic-structure/libkmenu-test.c), or see direct implementation at [kvmain.c](https://github.com/Alsve/koeva/blob/master/src/kvmain.c).
 

   