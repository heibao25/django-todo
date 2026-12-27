# django-todo

![待辦清單畫面](docs/images/todo.png)

## I. 專題簡介

使用 Django 實作待辦清單網站，提供任務的新增、編輯、刪除以及標記完成功能，並採用 SQLite 資料庫來儲存任務資料。

開發過程的筆記請見 [Django 學習日誌](docs/django-learning-notes.md)。

## II. 技術與工具

* Python 3
* Django 5.2：網站框架。
* SQLite：儲存任務資料。
* Bootstrap 5.3.5、Bootstrap Icons 1.11.3：頁面樣式與圖示，由 CDN 載入。

## III. 功能說明

### i. 功能總覽

| 功能 | 說明 | 網址 | 對應函式 |
|---|---|---|---|
| 顯示任務 | 左側為未完成的任務，依更新時間由新到舊排序；右側為已完成的任務 | `/` | `mytodo.views.todo` |
| 新增任務 | 從頁面下方的表單新增 | `/todo/addTask/` | `todo.views.addTask` |
| 標記為完成 | 將任務移到右側 | `/todo/mark_as_done/<pk>/` | `todo.views.mark_as_done` |
| 取消完成 | 將任務移回左側 | `/todo/mark_as_undone/<pk>/` | `todo.views.mark_as_undone` |
| 編輯任務 | 開啟編輯頁面修改任務內容 | `/todo/edit_task/<pk>/` | `todo.views.edit_task` |
| 刪除任務 | 刪除未完成的任務 | `/todo/delete_task/<pk>/` | `todo.views.delete_task` |
| 管理後台 | 檢視與搜尋所有任務 | `/admin/` | `todo.admin.TaskAdmin` |

### ii. 檔案結構

```text
django-todo
├─ manage.py             # Django 指令入口
├─ mytodo                # 專案設定
│  ├─ settings.py        # 專案設定檔
│  ├─ urls.py            # 網站路由
│  ├─ views.py           # 首頁
│  └─ static/css         # 自訂樣式
├─ todo                  # 任務功能的 app
│  ├─ models.py          # 定義 Task 資料表
│  ├─ views.py           # 新增、編輯、刪除與標記任務
│  ├─ urls.py            # 任務功能的路由
│  ├─ admin.py           # 管理後台設定
│  └─ migrations         # 資料庫變更紀錄
├─ templates
│  ├─ todo.html          # 首頁樣板
│  └─ edit_task.html     # 編輯頁面樣板
└─ docs                  # 學習日誌與截圖
```

### iii. 實作說明

#### 1. 任務屬性

`todo/models.py` 定義 `Task` 資料表，包含以下欄位：

| 欄位 | 說明 | 內容 |
|---|---|---|
| `task` | 任務內容 | 最多 200 個字元 |
| `is_completed` | 是否完成 | 預設為 `False` |
| `created_at` | 建立時間 | 新增時自動設定 |
| `updated_at` | 更新時間 | 每次儲存時自動更新 |

#### 2. 處理流程

以標記任務完成為例：

1. 使用者按下 Done，瀏覽器送出 `/todo/mark_as_done/<pk>/`。
2. `mytodo/urls.py` 將 `/todo/` 開頭的網址交給 `todo/urls.py`，再對應到 `mark_as_done()`。
3. `mark_as_done()` 依主鍵（primary key）找出任務，更新狀態後導回首頁。

```python
def mark_as_done(request, pk):
    task = get_object_or_404(Task, pk=pk)
    task.is_completed = True
    task.save()
    return redirect('todo')
```

## IV. 安裝與使用

### i. 系統需求

* Python 3.10 或以上版本。

### ii. 安裝與執行

1. 下載此專案，並進入專案資料夾。
2. 建立並啟動虛擬環境：

    ```bash
    python -m venv env
    source env/Scripts/activate    # Windows（Git Bash）
    source env/bin/activate        # macOS、Linux
    ```

3. 安裝 Django：

    ```bash
    pip install "Django>=5.2,<5.3"
    ```

4. 建立資料表：

    ```bash
    python manage.py migrate
    ```

5. 啟動開發伺服器：

    ```bash
    python manage.py runserver
    ```

6. 開啟瀏覽器，前往 <http://127.0.0.1:8000/>。

### iii. 操作說明

* 在頁面下方輸入任務內容，按下 Add 新增。
* 使用任務旁的 Done、Delete、Edit 按鈕管理任務，已完成的任務可以按 Undone 還原。
* 若要使用管理後台，請先建立管理員帳號，再前往 <http://127.0.0.1:8000/admin/>：

    ```bash
    python manage.py createsuperuser
    ```
