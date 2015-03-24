Although ES5specsim will not fail any tests in test262 if it is executed as default,
it will fail following 33 tests if the STRICT CONFORMANCE flag is on.

Reason: syntax error because of a function statement
- TestCases/ch10/10.4/10.4.2/10.4.2-1-2.js
- TestCases/ch12/12.14/12.14-13.js
- TestCases/ch12/12.8/S12.8_A3.js
- TestCases/ch12/12.8/S12.8_A4_T1.js
- TestCases/ch12/12.8/S12.8_A4_T2.js
- TestCases/ch12/12.8/S12.8_A4_T3.js
- TestCases/ch15/15.2/15.2.3/15.2.3.6/15.2.3.6-4-195.js
- TestCases/ch15/15.2/15.2.3/15.2.3.6/15.2.3.6-4-360-3.js
- TestCases/ch15/15.2/15.2.3/15.2.3.6/15.2.3.6-4-360-7.js
- TestCases/ch15/15.4/15.4.4/15.4.4.19/15.4.4.19-5-1.js 

Reason: expecting regular expression extension
- TestCases/ch07/7.8/7.8.5/S7.8.5_A1.4_T1.js
- TestCases/ch07/7.8/7.8.5/S7.8.5_A1.4_T2.js
- TestCases/ch07/7.8/7.8.5/S7.8.5_A2.4_T1.js
- TestCases/ch07/7.8/7.8.5/S7.8.5_A2.4_T2.js
- TestCases/ch15/15.10/15.10.2/15.10.2.10/S15.10.2.10_A2.1_T3.js
- TestCases/ch15/15.10/15.10.2/15.10.2.10/S15.10.2.10_A5.1_T1.js
- TestCases/ch15/15.10/15.10.2/15.10.2.13/S15.10.2.13_A1_T16.js
- TestCases/ch15/15.10/15.10.2/15.10.2.6/S15.10.2.6_A4_T7.js
- TestCases/ch15/15.10/15.10.2/15.10.2.9/S15.10.2.9_A1_T4.js
- TestCases/ch15/15.10/15.10.2/S15.10.2_A1_T1.js
 
Reason: expecting unicode definition other than Unicode 3.0
- TestCases/ch09/9.3/9.3.1/S9.3.1_A2.js
- TestCases/ch09/9.3/9.3.1/S9.3.1_A3_T1.js
- TestCases/ch09/9.3/9.3.1/S9.3.1_A3_T2.js
- TestCases/ch15/15.1/15.1.2/15.1.2.2/S15.1.2.2_A2_T10.js
- TestCases/ch15/15.10/15.10.2/15.10.2.12/S15.10.2.12_A1_T1.js
- TestCases/ch15/15.10/15.10.2/15.10.2.12/S15.10.2.12_A2_T1.js
- TestCases/ch15/15.5/15.5.4/15.5.4.20/15.5.4.20-3-2.js
- TestCases/ch15/15.5/15.5.4/15.5.4.20/15.5.4.20-3-3.js
- TestCases/ch15/15.5/15.5.4/15.5.4.20/15.5.4.20-3-4.js
- TestCases/ch15/15.5/15.5.4/15.5.4.20/15.5.4.20-3-5.js
- TestCases/ch15/15.5/15.5.4/15.5.4.20/15.5.4.20-3-6.js

Reason: expecting Annex B extension
- TestCases/ch15/15.5/15.5.4/15.5.4.11/S15.5.4.11_A5_T1.js
- TestCases/ch15/15.2/15.2.3/15.2.3.6/15.2.3.6-2-17-1.js

NOTE:
ES5specsim will not finish following 3 tests within adequate time.
- TestCases/ch15/15.1/15.1.3/15.1.3.1/S15.1.3.1_A2.5_T1.js
- TestCases/ch15/15.1/15.1.3/15.1.3.2/S15.1.3.2_A2.5_T1.js
- TestCases/ch15/15.4/15.4.5/15.4.5.2/S15.4.5.2_A3_T4.js

NOTE:
The reason for failing S15.5.4.11_A5_T1 is tricky.
The test includes a string literal as an argument of $ERROR function.
This string literal includes character sequence /^(a+)\1*,\1+$/
which looks like a regular expression literal, but it is not actually.
In a string literal, \1 is interpreted as an octal escape sequence
which cause a syntax error when Annex B extensions are disabled.

You can execute test262 visiting http://kotarondo.github.io/es5specsim/tests/test262.html