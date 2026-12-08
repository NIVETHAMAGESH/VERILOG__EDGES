# Common Pitfalls 

## 1. Variable type usasge:
```systemverilog
bit [7:0] addr;
byte addr ;
```
Note: Both are of 8-bit variable, but the `bit is unsigned` and `byte is signed`.

>a byte variable can only count up to 127, not the 255 (It has the range -128 to +127.) 


to match them:
```systemverilog
bit signed [7:0] addr;
byte addr;
```
We can flip the default signedness of either type using the signed or unsigned modifiers:
```systemverilog
// Default unsigned -> explicitly signed
bit signed [7:0] addr1; 

// Default signed -> explicitly unsigned
byte unsigned addr2;
```

## 2. If the hardware tries to drive an  `X or Z`, these values are converted to a `two-state` value, and the testbench code may never know. Always check for propagation of unknown values using the `$isunknown` operator that returns 1 if any bit ofthe expression is X or Z.

## 3. foreach statement for multidimensional arrays 

```systemverilog
foreach(array_1[i,j])
  begin
    -----
  end
```
## 4. Array Operations
>NOT ALLLOWED : You cannot perform aggregate arithmetic operations such as addition on arrays.

>ALLOWED      : comapre ( array_1 == array_2)  and copy ( array_2 = array_1)

## 5. Packed: COUNT+SIZE , Unpacked: SIZE+COUNT
```systemverilog
bit [3:0] [7:0] array_1; // 4 bytes : `packed` array, SIZE: 8 bits per array , COUNT : 4 such array
```
```systemverilog
bit [7:0] [3:0] array_1; // 8 nibbles : packed array, SIZE: 4 bits per array , COUNT : 8 such array
```

>Their Organisation is different
```systemverilog
bit [7:0] array_1 [3:0]; // 4 bytes :`unpacked` array, SIZE: 8 bits per array , COUNT : 4 such array : `not necessarily contiguous`
```
```systemverilog
bit [3:0] array_1 [7:0] ; // 8 nibbles : unpacked array, SIZE: 4 bits per array , COUNT : 8 such array :`not necessarily contiguous`
```

## 6.
To wait for a change in an array, have to use a packed array. Perhaps the `testbench might need to wake up when a memory changes` value, so we use the` @ operator`. But this is only legal with `scalar values` and `packed arrays`
>Packed array → can be treated as one value → `@whole_array` can detect a value change

## 7.
```systemverilog
int dyn[], d2[];          // Empty dynamic arrays
initial begin
  dyn = new[5];           // Allocate 5 elements
  foreach (dyn[j])
    dyn[j] = j;           // Initialize the elements
  d2 = dyn;               // Copy a dynamic array
  d2[0] = 5;              // Modify the copy
  $display(dyn[0],d2[0]); // See both values (0 & 5)
  dyn = new[20](dyn);     // Expand and copy
  dyn = new[100];         // Allocate 100 new integers
                   // Old values are lost
  dyn.delete;             // Delete all elements
```

## 8. Queue Advantages:
When a queue is created , `SystemVerilog actually allocates extra space` so you can quickly add extra elements. Note that you `do not need to call the new[]` operator for a queue. 
```sytemverilog
int qm1[$] = {1,3,4,5,6};
int qm2[$] = {2,3};
int k = 2;

qm1.insert(1,k);       // {1,2,3,4,5,6}    Insert k before 3
qm1.delete(1);         // {1,3,4,5,6}       Delete the element #1
qm1.push_front(7);     // {7,1,3,4,5,6}     insert at front

k = qm1.pop_back();    // {7,1,3,4,5}       k = 6
qm2.push_back(4);      // {2,3,4}           insert at back
k = qm2.pop_front();   // {3,4}             k = 2
foreach (qm1[i])
    $display(qm1[i]);  // display the element of the entire queue
qm2.delete();          // delete entire queue
```


## 9.SystemVerilog only allocates memory for an element when you write to it - happens in `Associative array`
assoc[*]

## 10. Array Methods:
NOTE : only on unpacked array types :fixed, dynamic, queue, and associative
```systemverilog
// Array reduction methods
int cnt, sa;
int da [] = {10,1,8,3,5,5};

cnt = da.sum with (item > 7);    // [10,8]
sa  = da.sum with (item == 5);   // [5,5]

// Sorting methods
int da [] = {10,1,7,3,4,4};

da.reverse();    // {4,4,3,7,1,10}
da.sort();       // {1,3,4,4,7,10}
da.rsort();      // {10,7,4,4,3,1}
da.shuffle();    // {10,4,3,7,1,4}
```
```systemverilog
// Array locator methods: min, max, unique

int da[6] = {1,5,2,6,8,6};
int mq[$];

mq = da.min();        // [1]
mq = da.max();        // [8]
mq = da.unique();     // [1,5,2,6,8]

int da[6] = {1,7,2,6,8,4};

mq = da.find_first with (item > 5);        // [7]
mq = da.find_first_index with (item > 5);  // [1]   da[1] = 7
mq = da.find_last with (item > 5);          // [8]
mq = da.find_last_index with (item > 5);   // [4]   da[4] = 8


int f[6] = ‘{1,6,2,6,8,6};
int q[$] = ‘{1,3,5,7}, tq[$];
tq = q.min;                // {1}
tq = q.max;                // {7}
tq = f.unique;             // {1,6,2,8}             
                

min()
max()
unique()
find_first()
find_first_index()
find_last()
find_last_index()
```


