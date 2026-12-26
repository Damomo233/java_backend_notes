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
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

class BallotCounts {
    static Map<String, Integer> count(List<String> votes) {
        Map<String, Integer> counts = new LinkedHashMap<>();
        for (String vote : votes) {
            counts.merge(vote, 1, Integer::sum);
        }
        return counts;
    }

    static List<String> leaders(Map<String, Integer> counts) {
        List<String> result = new ArrayList<>();
        int highest = 0;
        for (Map.Entry<String, Integer> entry : counts.entrySet()) {
            int current = entry.getValue();
            if (current > highest) {
                highest = current;
                result.clear();
            }
            if (current == highest && current > 0) {
                result.add(entry.getKey());
            }
        }
        return result;
    }

    public static void main(String[] args) {
        Map<String, Integer> counts =
                count(List.of("展厅", "书屋", "展厅", "剧场", "书屋"));
        System.out.println(counts);
        System.out.println(leaders(counts));
        System.out.println(leaders(count(List.of())));
    }
}
```

实测输出 `{展厅=2, 书屋=2, 剧场=1}`、`[展厅, 书屋]` 和 `[]`。使用 `LinkedHashMap` 使并列者按选项首次出现的顺序列出。

## 3. 零票与未登记选项

如果需要在结果中显示零票选项，先用所有合法选项初始化为 0，再逐条计数。选项来自外部输入时，先确定如何处理不在候选表中的值，否则 `merge` 会直接把它写入计数表。此处 `leaders` 只选出至少得一票的选项。

若共有 `n` 条记录、`k` 个不同的选项，哈希分布良好时，计数和扫描结果合计期望时间为 `O(n + k)`，计数表空间为 `O(k)`。
