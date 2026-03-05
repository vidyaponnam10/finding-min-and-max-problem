# finding-min-and-max-problem
"Python program to find the maximum and minimum elements in an array. It scans the array once, compares each element, and updates the max and min values efficiently. Time Complexity: O(n), Space Complexity: O(1). Great for beginners learning arrays and loops."
arr = list(map(int,input().split()))
max_val = arr[0]
min_val = arr[0]
for num in arr:
    if num > max_val:
        max_val = num
    if num < min_val:
        min_val = num 
print("max_val:",max_val)
print("min_val:",min_val)
