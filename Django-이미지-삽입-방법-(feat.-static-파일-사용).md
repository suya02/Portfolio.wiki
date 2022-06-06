
1. 프로젝트 생성 후 처음 생성한 앱(mysite)의 settings.py에 코드 추가
STATIC_ROOT = os.path.join(BASE_DIR, 'static')

2. urls.py에 코드 추가
from django.conf.urls.static import static 
from django.conf import settings

urlpatterns 에 추가
static(settings.STATIC_URL, document_root=settings.STATIC_ROOT)

3. 진행중인 프로젝트 폴더 아래 static 이라는 새 폴더 생성 후 > 이미지 폴더 생성 > 이미지 넣기
(html 코드에서 이미지 넣을 때는 src = "/static/images/__.jpg" 형식)