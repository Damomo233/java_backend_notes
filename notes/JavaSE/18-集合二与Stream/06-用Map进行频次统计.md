# Lecture 6：用 Map 进行频次统计

## Learning Objectives

- 把逐条记录累积成一张频次表。
- 用 `getOrDefault` 或 `merge` 处理第一次出现和已有计数。
- 正确处理并列第一、零票与空输入。

## 1. 把累计次数作为值

**频次表（Frequency Map）** 用分类项作键，用出现次数作值。处理每一条记录时，若该项尚未计数，就写入 1。若已有计数，就将原值加 1。以统计投票人数为例：    

需求：
- 某个班级80名学生，现在需要组织秋游活动，班长提供了四个景点依次是（A、B、C、D），每个学生只能选择一个景点，请统计出最终哪个景点想去的人数最多。    

分析
- 将80个学生选择的数据拿到程序中去，[A, A, B, A, B, C, D, ...]
- 准备一个Map集合用于存储统计的结果，Map<String, Integer>，键是景点，值代表投票数量。
- 遍历80个学生选择的景点，每遍历一个景点，就看Map集合中是否存在该景点，不存在存入“景点=1”，存在则其对应值+1。

## 2. 计数与找出所有最高项

```java
public class MapDemo4 {

    public static void main(String[] args) {
        // 1、把80个学生选择的景点数据拿到程序中来。
        List<String> data = new ArrayList<>();
        String[] selects = {"A", "B", "C", "D"};
        Random r = new Random();
        for (int i = 1; i <= 80; i++) {
            // 每次模拟一个学生选择一个景点，存入到集合中去。
            int index = r.nextInt(4); // 0 1 2 3
            data.add(selects[index]);
        }
        System.out.println(data);

        // 2、开始统计每个景点的投票人数
        // 准备一个Map集合用于统计最终的结果
        Map<String, Integer> result = new HashMap<>();

        // 3、开始遍历80个景点数据
        for (String s : data) {
            // 问问Map集合中是否存在该景点
            if(result.containsKey(s)){
                // 说明这个景点之前统计过。其值+1. 存入到Map集合中去
                result.put(s, result.get(s) + 1);
            }else {
                // 说明这个景点是第一次统计，存入"景点=1"
                result.put(s, 1);
            }
        }
        System.out.println(result);
    }
}
```


## 3. 零票与未登记选项

如果需要在结果中显示零票选项，先用所有合法选项初始化为 0，再逐条计数。

若共有 `n` 位学生、`k` 个不同的选项景点时，哈希分布良好时，计数和扫描结果合计期望时间为 `O(n + k)`，计数表空间为 `O(k)`。
