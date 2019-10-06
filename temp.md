问题
Sublime 下报错 ：ModuleNotFoundError: No module named 'pymysql

解决：
import sys
print(sys.executable)
print(sys.path)

查看打印信息：
/usr/local/bin/python3
['/Users/lc/code/test', '/Library/Frameworks/Python.framework/Versions/3.7/lib/python37.zip', '/Library/Frameworks/Python.framework/Versions/3.7/lib/python3.7', '/Library/Frameworks/Python.framework/Versions/3.7/lib/python3.7/lib-dynload', '/Users/lc/Library/Python/3.7/lib/python/site-packages', '/Library/Frameworks/Python.framework/Versions/3.7/lib/python3.7/site-packages']

说明：
环境 Python3
