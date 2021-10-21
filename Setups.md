To add a new button you need:
1) Find MarkingMenuModelContainer scriptable object

![image](https://user-images.githubusercontent.com/57664455/132525400-a0b248c6-fd50-45d2-a45b-a076977a0f69.png)

2) Add an item in the Items list
3) Enter DisplayName, Relative position, Pivot, and Size, and Type of new item
4) Custom Item Id  must be unique for each item
5) Create your own ScriptableObject with public functions you need and add these functions to the UnityEvent field

![image](https://user-images.githubusercontent.com/57664455/132525703-fc4a1434-b239-444d-941a-66def7b932d3.png)
![image](https://user-images.githubusercontent.com/57664455/132525938-a81092ae-15d6-4578-9903-d959ff5dddd1.png)