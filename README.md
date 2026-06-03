
---

# taskflow.py

```python
import argparse
import json
import os
from typing import List, Dict

DATA_FILE = "tasks.json"


def load_tasks() -> List[Dict]:
    if not os.path.exists(DATA_FILE):
        return []

    with open(DATA_FILE, "r", encoding="utf-8") as file:
        return json.load(file)


def save_tasks(tasks: List[Dict]) -> None:
    with open(DATA_FILE, "w", encoding="utf-8") as file:
        json.dump(tasks, file, ensure_ascii=False, indent=2)


def add_task(title: str) -> None:
    tasks = load_tasks()

    task = {
        "id": len(tasks) + 1,
        "title": title,
        "done": False
    }

    tasks.append(task)
    save_tasks(tasks)

    print(f"已添加任务：{title}")


def list_tasks() -> None:
    tasks = load_tasks()

    if not tasks:
        print("暂无任务。")
        return

    for task in tasks:
        status = "x" if task["done"] else " "
        print(f'{task["id"]}. [{status}] {task["title"]}')


def mark_done(task_id: int) -> None:
    tasks = load_tasks()

    for task in tasks:
        if task["id"] == task_id:
            task["done"] = True
            save_tasks(tasks)
            print(f"任务已完成：{task['title']}")
            return

    print("未找到该任务。")


def delete_task(task_id: int) -> None:
    tasks = load_tasks()

    new_tasks = [task for task in tasks if task["id"] != task_id]

    if len(new_tasks) == len(tasks):
        print("未找到该任务。")
        return

    for index, task in enumerate(new_tasks, start=1):
        task["id"] = index

    save_tasks(new_tasks)
    print("任务已删除。")


def main() -> None:
    parser = argparse.ArgumentParser(
        description="TaskFlow CLI - 命令行待办事项管理器"
    )

    subparsers = parser.add_subparsers(dest="command")

    add_parser = subparsers.add_parser("add", help="添加任务")
    add_parser.add_argument("title", help="任务内容")

    subparsers.add_parser("list", help="查看任务")

    done_parser = subparsers.add_parser("done", help="完成任务")
    done_parser.add_argument("id", type=int, help="任务 ID")

    delete_parser = subparsers.add_parser("delete", help="删除任务")
    delete_parser.add_argument("id", type=int, help="任务 ID")

    args = parser.parse_args()

    if args.command == "add":
        add_task(args.title)
    elif args.command == "list":
        list_tasks()
    elif args.command == "done":
        mark_done(args.id)
    elif args.command == "delete":
        delete_task(args.id)
    else:
        parser.print_help()


if __name__ == "__main__":
    main()
