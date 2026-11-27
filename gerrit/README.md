p



# Resolve conflict
~~~
1. Backup
git branch backup-$(date +%Y%m%d)
git stash -u

2. Làm sạch (đang đứng ở <branch> sẵn)
git rebase --abort
git checkout <remote>/branch>

git fetch <remote> <branch>
git reset --hard <remote>/<branch>
git clean -fd

git submodule update --init

3. Lấy commit review về, đặt lên trên <branch> mới nhất
git fetch <remote> refs/changes/<xx>/<change>/<patchset>
git cherry-pick FETCH_HEAD

4. Sửa conflict nếu có, rồi push
git add <file> → git cherry-pick --continue
git push <remote> HEAD:refs/for/<branch>
~~~