from mpp-solar dir, install required packaged
```bash
~/mpp-solar $ pip install -r api/requirements.txt
```
then start api
```bash
~/mpp-solar $ uvicorn api.app.main:app --reload
```