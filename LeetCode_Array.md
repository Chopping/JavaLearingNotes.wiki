## LeetCode 数组：

### 1. 从排序数组中删除重复项
给定一个排序数组，你需要在原地删除重复出现的元素，使得每个元素只出现一次，返回移除后数组的新长度。

不要使用额外的数组空间，你必须在原地修改输入数组并在使用 O(1) 额外空间的条件下完成。

&nbsp;&nbsp;解题：这题采用的是快慢指针遍历，慢指针指向最新的未重复的元素。快指针指向遍历数组的最新的元素

算法：时间复杂度为O(n),空间复杂度为O(1)

### 示例：
>给定数组 nums = [1,1,2], 
>
>函数应该返回新的长度 2, 并且原数组 nums 的前两个元素被修改为 1, 2。 
>
>你不需要考虑数组中超出新长度后面的元素。
```
class Solution {
    // 去重函数，返回去重后数组的大小
    public int removeDuplicates(int[] nums) {
        // 利用k,i两个指针进行移动进而覆盖重复的项
        int k = 0;
        for(int i = 1; i < nums.length; i ++){
            if(nums[i] != nums[k]){
                nums[++k] = nums[i];
            }
        }        
        return k+1;
    }
}
```
---
### 2. 买卖股票的最佳时机II
给定一个数组，它的第 i 个元素是一支给定股票第 i 天的价格。
设计一个算法来计算你所能获取的最大利润。你可以尽可能地完成更多的交易（多次买卖一支股票）。

注意：你不能同时参与多笔交易（你必须在再次购买前出售掉之前的股票）。

### 示例：
>输入: [7,1,5,3,6,4]
>
>输出: 7
>
>解释: 在第 2 天（股票价格 = 1）的时候买入，在第 3 天（股票价格 = 5）的时候卖出, 这笔交易所能获得利润 = 5-1 = 4 。
>
>    随后，在第 4 天（股票价格 = 3）的时候买入，在第 5 天（股票价格 = 6）的时候卖出, 这笔交易所能获得利润 = 6-3 = 3 。

>输入: [1,2,3,4,5]
>
>输出: 4
>
>解释: 在第 1 天（股票价格 = 1）的时候买入，在第 5 天 （股票价格 = 5）的时候卖出, 这笔交易所能获得利润 = 5-1 = 4 。
>
>     注意你不能在第 1 天和第 2 天接连购买股票，之后再将它们卖出。
>
>     因为这样属于同时参与了多笔交易，你必须在再次购买前出售掉之前的股票。

&nbsp;&nbsp;解题思路：把给的数组内的每一个`递增序列`找出来，并且将每个序列的`最大最小值差`求和即得答案。

算法：空间复杂度为`O(1)`，时间复杂度为`O(n)`

Code:
```
class Solution {
    public int maxProfit(int[] prices) {
        // 贪心算法 只寻找数组里全部的递增序列求和
        int ans=0;
        int LEN = prices.length;
        if(LEN<2){
            return 0;
        }
        for(int i=1;i<LEN;i++){
            ans = prices[i]>prices[i-1]? ans+(prices[i]-prices[i-1]):ans;
        }
        return ans;
    }
}
```

---
### 3. 旋转数组
给定一个数组，将数组中的元素向右移动 k 个位置，其中 k 是非负数。

### 示例：
>输入: [1,2,3,4,5,6,7] 和 k = 3
>
>输出: [5,6,7,1,2,3,4]
>
>解释:
>
>     向右旋转 1 步: [7,1,2,3,4,5,6]
>
>     向右旋转 2 步: [6,7,1,2,3,4,5]
>
>     向右旋转 3 步: [5,6,7,1,2,3,4]

&nbsp;&nbsp;解题：借鉴了[LeetCode】Rotate Array 旋转数组](https://blog.csdn.net/congduan/article/details/45222503)，里面提到了一个`三步翻转法`，出自*算法珠玑*。讲的就是如何原地将数组局部翻转

算法：空间复杂度为`O(1)`，时间复杂度为`O(n)`

Code:
```
public void rotate(int[] nums, int k) {
        // 三步翻转法 算法珠玑
        // 处理输入参数
        if(k==0||nums==null){
            return;
        }
        k %= nums.length;
        
        // 开始翻转，先左后右，最后整体翻转。这里容易出现数组越界
        for(int i = 0; i<(nums.length-k)/2;i++){
            int temp = nums[i];
            nums[i] = nums[nums.length - k - i - 1];
            nums[nums.length - k - i - 1] = temp;
        }
        // 还比较容易出错的是判断条件 i < k/2 ，其中，边界应为大小的一半
        for(int i = 0; i<k/2;i++){
            int temp = nums[nums.length - k+i];
            nums[nums.length - k+i] = nums[nums.length - i - 1];
            nums[nums.length - i - 1] = temp;
        }
        
        for(int i = 0; i<nums.length/2;i++){
            int temp = nums[i];
            nums[i] = nums[nums.length - i - 1];
            nums[nums.length - i - 1] = temp;
        }
        
    }
```

---
### 4. 存在重复
给定一个整数数组，判断是否存在重复元素。如果任何值在数组中出现至少两次，函数返回 true。如果数组中每个元素都不相同，则返回 false。

### 示例1：

>输入: [1,2,3,1]
>
>输出: true

>输入: [1,2,3,4]
>
>输出: false

&nbsp;&nbsp;解题：这题解法很多，二分+鸽笼、双指针找环等都能实现，下面用的是Java API提供的排序+遍历比对。
可以借鉴：[[Leetcode] Find the Duplicate Number 找到重复数字](https://segmentfault.com/a/1190000003817671)

算法：时间复杂度为O(n*logn),空间复杂度为O(1)

Code:
```
public boolean containsDuplicate(int[] nums) {
    Arrays.sort(nums);
     for (int i = 0; i < nums.length-1; i++) {
         if (nums[i] == nums[i + 1]) {
             return true;
         }
     }

     return false;
    }
```

---
### 5. 只出现一次的数字：
给定一个非空整数数组，除了某个元素只出现一次以外，其余每个元素均出现两次。找出那个只出现了一次的元素。

你的算法应该具有线性时间复杂度。 你可以不使用额外空间来实现吗？

### 示例：
>输入: [2,2,1]
>
>输出: 1
>
>输入: [4,1,2,1,2]
>
>输出: 4

解题：这题有很多一般的解法：利用Map生成多组映射，然后查找之出现一次的元素 | 先排序然后依次按步数为2（因为除了一个以外其他的数字都出现了两次）进行遍历，比较相邻的数字是否相等。这里讲解一种高效并且充分利用了逻辑运算的方法：即利用异或运算的特性，将数组内所有的数进行异或计算（二进制：相同数异或为0，不同数异或1 => A^A = 0 A^0 = A）

算法：时间复杂度为O(n)，空间复杂度为O(1)

Code:
```
public int singleNumber(int[] nums) {
        int temp = 0;
        for(int a:nums){
            temp^=a;
        }
        return temp;
    }
```
