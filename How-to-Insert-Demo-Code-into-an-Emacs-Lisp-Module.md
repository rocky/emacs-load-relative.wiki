I use a style of Emacs Lisp coding that uses many small files over fewer or a single large file. I think the reason this style has not been used more often is lack of widespread use of a package like *load-relative*. 

Sometimes at the end of the small file, I have demo code that shows off what the program does. If one runs just that file, the demo code runs. However since these files are "modules" of some sort and are generally loaded or require'd from somehwere else one doesn't want to run the demo code if that code is embedded from someplace else.

This demo code is also useful during development or to experiment with the code.

This is not a new idea. I learned about it the first edition of Mark Pilgrim's "Dive into Python". In Python you put:

```python
    if __name__=='__main__':
      # demo code goes here
      # ...
```

```ruby
In Ruby you can write:

   if $0 == __FILE__
     # demo code goes here
   end
```
  
In Perl, although `$0 == __FILE__` still works, it is shorter to use:

```perl
   if (caller) {
     # ...
   }
```

And if you are interested in how to do in *bash*, *zsh*, or *ksh*, let me know.

Okay, so what would be the equivalent in Emacs Lisp? I think what I want is code that gets run only when you run eval-buffer(). For this, the test:

```lisp
   (eq (car eval-buffer-list) (current-buffer))
```

will work.

Here is a complete example:

```
    (provide 'foo-foo)
    (setq foo-foo 10)
    ;; Demo code only executed when eval'ing current-buffer
    (if (eq (car eval-buffer-list) (current-buffer))
        (message "foo-foo is %d" foo-foo)
    )
```

If you byte comple this file, or load-file() or require() it, the demo code is not run.
