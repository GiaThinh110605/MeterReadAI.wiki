Git Workflow

1. Tạo branch
git checkout -b tên_nhánh

2. Kiểm tra thay đổi
git status

3. Thêm file
git add file_thay_đổi

4. Commit
git commit -m "chú thích mình làm gì"

5. Push lên GitHub
git push  (lần đầu tiên nó sẽ hiện dưới cmd hoặc terminal git push ... copy đó và push lên, các lần sau chỉ cần git push là xong)

6. Tạo Pull Request

Trên GitHub:

Repository
→ Compare & pull request
→ base: main
→ compare: handle-three-datasets
→ Create pull request

7. Review & Merge
Pull Request
→ Review code
→ Approve (Gia thịnh sẽ là người approve code).
→ Merge pull request
→ Confirm merge

8. Các thành viên
- Quay trở về nhánh main, kéo code nhánh chính để tránh conflict: git checkout main
- kéo code: git pull

*** Rồi làm gì quay lại bước 1 -> bước 8 xoay vòng

Quy tắc: Không push trực tiếp vào main. Mọi thay đổi cần đi qua Branch → Pull Request → Review → Merge.