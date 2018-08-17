引自：http://www.wklken.me/posts/2013/08/18/python-extra-functools.html

应用：典型的，函数在执行时要带上必要的参数进行调试，然后，有时候参数可以在被调用前提前获知。这种情况下，一个函数或多个参数预先就能用上，以便函数能更少的参数进行调用。

#args/keywords 调用partial时参数

def partial(func, *args, **keywords):

    def newfunc(*fargs, **fkeywords):

        newkeywords = keywords.copy()

        newkeywords.update(fkeywords)

        return func(*(args + fargs), **newkeywords) #合并，调用原始函数，此时用了partial的参数

    newfunc.func = func

    newfunc.args = args

    newfunc.keywords = keywords

    return newfunc



声明：

urlunquote = functools.partial(urlunquote, encoding='latin1')

当调用 urlunquote(args, *kargs)

相当于 urlunquote(args, *kargs, encoding='latin1')


例子：
import functools

def add(a, b):
    return a + b

add(4, 2)
6

plus3 = functools.partial(add, 3)

plus5 = functools.partial(add, 5)

plus3(4)
7
plus3(7)
10

plus5(10)
15
