## LeetCode 数组：

1. 给定一个排序数组，你需要在原地删除重复出现的元素，使得每个元素只出现一次，返回移除后数组的新长度。
不要使用额外的数组空间，你必须在原地修改输入数组并在使用 O(1) 额外空间的条件下完成。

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