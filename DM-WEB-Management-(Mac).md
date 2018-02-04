## Table of Content
* <a href='#dmsnu'> dm.snu.ac.kr 관리하기</a>
* <a href='#prof'> 교수님 홈페이지 관리하기</a>
---


## <a id='dmsnu'>dm.snu.ac.kr 관리하기</a>

### Specification
- Python Flask
- Python 2 (Python 2.7)
- No Models

### Python 2 : Virtual Environment 이용하기
---
##### Anaconda

```bash
conda create -n python python=2.7
source activate python2
source deactivate
```

##### virtualenv


### Run Server using Flask
---
```bash
FLASK_APP=app.py flask run
```

### Push changes to GitHub
```bash
git status
git add . # stage all changed file OR git add <FILENAME>
git commit -m "COMMIT MESSAGE" # add commit message
git push
```

### Deploy
```bash
ssh USERNAME@110.10.174.85
cd /var/apps/dm.snu.ac.kr/  #서버내에 코드가 저장된 폴더로 이동
sudo -u web git pull origin master # git 코드를 서버로 붙여넣기
sudo service snudm restart #재시작
```

### Add Web Admin
웹페이지 관리자 권한이 있는 (root 권한) 사람만 유저를 새롭게 추가할 수 있다.

```bash
ssh ADMIN@110.10.174.85 # One of Admins 
sudo addduser USERNAME
sudo vim /etc/group
sudo :x:27: ..., USERNAME
```

### Trobleshooting

##### Symptom
Python 2의 virtual Env를 사용함에도 불구하고 계속해서 Python 3(Root Ananconda)의 Flask를 사용함

##### Example
```
Traceback (most recent call last):
  File "/Users/dongmin.shin/anaconda3/bin/flask", line 6, in <module>
    sys.exit(flask.cli.main())
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 513, in main
    cli.main(args=args, prog_name=name)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 380, in main
    return AppGroup.main(self, *args, **kwargs)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/core.py", line 697, in main
    rv = self.invoke(ctx)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/core.py", line 1066, in invoke
    return _process_result(sub_ctx.command.invoke(sub_ctx))
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/core.py", line 895, in invoke
    return ctx.invoke(self.callback, **ctx.params)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/core.py", line 535, in invoke
    return callback(*args, **kwargs)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/decorators.py", line 64, in new_func
    return ctx.invoke(f, obj, *args[1:], **kwargs)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/click/core.py", line 535, in invoke
    return callback(*args, **kwargs)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 423, in run_command
    app = DispatchingApp(info.load_app, use_eager_loading=eager_loading)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 152, in __init__
    self._load_unlocked()
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 176, in _load_unlocked
    self._app = rv = self.loader()
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 237, in load_app
    rv = locate_app(self.app_import_path)
  File "/Users/dongmin.shin/anaconda3/lib/python3.6/site-packages/flask/cli.py", line 90, in locate_app
    __import__(module)
  File "/Users/dongmin.shin/Development/dm.snu.ac.kr/app.py", line 121
    print request.view_args
                ^
SyntaxError: Missing parentheses in call to 'print'
```

##### Solution
Python 3의 Flask를 지운다.

```bash
source deactivate # if use Anaconda Virtual Env
which pip # ~/anaconda3/pip
pip uninstall flask
```
> 완벽한 솔루션이라고 할 수는 없다. Python 3의 flask를 사용하고 싶을 수 있다. 기본적으로 웹 개발시, 프로젝트 별로 가상환경을 따로 파기는 하지만, root에 깔려있는 Flask의 priority를 낮춰주는 방법이 필요하다.

---
## <a id='prof'> 교수님 홈페이지 관리하기</a>

##### FTP 프로그램 설치
- [FileZila](https://filezilla-project.org/)
- etc.

##### FTP 접속
  - Host : dm.snu.ac.kr
  - Protocal : FTP
  - Logon Type : Normal(일반)
  - User : **zoon**
  - Password : 홈페이지 관리자 문의
![image](https://ws4.sinaimg.cn/large/006tNc79gy1fo4iu1cw80j30t00vkwl7.jpg)


##### 수정
  - 수정해야할 파일 : `public_html/index.html`
  - 해당 파일을 FTP 프로그램을 통해 다운로드 받은 후, 로컬에서 수정
  - FTP 프로그램으로 통해 수정된 파일을 업로드하여 덮어쓰기
  ![image](https://ws3.sinaimg.cn/large/006tNc79gy1fo4iuiaowbj30ts0wc10f.jpg)


### Todo
---
- pip version specification
- wiki page로 md 옮기기