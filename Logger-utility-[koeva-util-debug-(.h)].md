## Introduction

   This feature is a set of macro defined to reduce assertion of memory and basic return code checking and logging, and also _throwing exception_ by using goto statement to jump to exit program and doing some graceful exit instead of doing unpredictable error without any message explained.

### Usage

   Include the header file to your code. The lists of macro are following:

   * **#define KV_VERBOSE** : Defined at compiling time of the program, enable `LOG_x` macro to print log to `stderr`.
   * **#define KV_VERBOSE_WFORMAT** : Defined at compiling time of the program, enable UNIX terminal formatting.
   * **#define KV_DEBUG** : Defined at compiling time of the program, enable `LOG_D`, accompanied with `KV_VERBOSE`.
   * **#define LOG_I, LOG_W, LOG_E (msg, ...)**: 

     Basic logging for Info, Warning, Error, act as `fprintf(stderr, msg)`, when `KV_VERBOSE_WFORMAT`, the output format is Bold for info, Yellow foreground for warning, Red foreground for error.

   * **#define LOG_D(msg, ...)**: Logging that only print debug message when `KV_DEBUG` is defined.
   * **#define ASSERT(assert, msg, ...)**: 

     Logging that make use of `LOG_E`, and retrofitted with `goto error` for jump exit.

   * **#define ASSERT_MEM(mem)**: Assert memory macro for `malloc`. use `LOG_E`, and `goto error` when error occur.
   * **#define ASSERT_DEBUG(assert, msg)**:Assertion but using `LOG_D` as mean of writing error.
   * **#define KV_ERROR(msg, ...)**: Logging error and `goto error` jump, without assertion.

### Example

   See simple example [here](https://github.com/Alsve/koeva/blob/master/test-basic-structure/kutild.c).