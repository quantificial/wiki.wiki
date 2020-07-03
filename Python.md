## Quick Start

## Class Test

```
"""
test class
"""

class Test(object):
    
    x = 10

    def __init__(self):
        print("init")
        self.y = 20

    def query_info(self):
        print("query")
        return [{"id": "1"}, {"id":"10"}]

    def query_id(self):
        return 0



trail = Test()

info = trail.query_info()

print(info)

trail.query_id()


print(trail.x)
print(trail.y)

```

## Resources

Pyramid, a Python Web Framework

https://trypyramid.com/
