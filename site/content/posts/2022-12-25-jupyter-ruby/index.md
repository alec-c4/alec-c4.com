---
title: 'Running ruby on jupyter notebooks'
description: 'How to run ruby code in jupyter notebooks'
pubDate: 2022-12-25
slug: 2022-12-25-jupyter-ruby
tags: ['ruby']
---

Missed me? Don’t worry - I’m back, and I’d like to share an awesome thing I’ve found today.

You may have heard about [Jupyter notebooks](https://jupyter.org/) - an awesome web application which allows you to run python code in a browser. There is another similar project - [Livebook](https://livebook.dev/) which allows running Elixir code in a browser.

But what to do if you are a ruby developer and `irb` and `pry` are not enough for you? Fortunately, with the [iruby](https://github.com/SciRuby/iruby) gem you can run ruby code in Jupyter notebooks. So, let's start.

First, you need to install Jupyter Notebook if it isn't installed on your laptop yet.

Install [python 3](https://www.python.org/). Let's check our versions

```bash
❯ python3 --version
Python 3.10.9
❯ pip3 --version
pip 22.3.1 from /Users/alec/Library/Python/3.10/lib/python/site-packages/pip (python 3.10)
```

Looks good. You may need to update pip.

```bash
❯ pip3 install --upgrade pip
Requirement already satisfied: pip in ./Library/Python/3.10/lib/python/site-packages (22.3.1)
```

Then install Jupyter

```bash
❯ pip3 install jupyter
Requirement already satisfied: jupyter in /usr/local/lib/python3.10/site-packages (1.0.0)
Requirement already satisfied: jupyter-console in /usr/local/lib/python3.10/site-packages (from jupyter) (6.4.4)
Requirement already satisfied: ipykernel in /usr/local/lib/python3.10/site-packages (from jupyter) (6.19.4)
Requirement already satisfied: nbconvert in /usr/local/lib/python3.10/site-packages (from jupyter) (7.2.7)
Requirement already satisfied: qtconsole in /usr/local/lib/python3.10/site-packages (from jupyter) (5.4.0)
Requirement already satisfied: ipywidgets in /usr/local/lib/python3.10/site-packages (from jupyter) (8.0.4)
...................
```

Let's check our installation

```bash
❯ jupyter notebook
[I 22:51:29.176 NotebookApp] Serving notebooks from local directory: /Users/alec
[I 22:51:29.176 NotebookApp] Jupyter Notebook 6.5.2 is running at:
[I 22:51:29.176 NotebookApp] http://localhost:8888/?token=1234567890
[I 22:51:29.176 NotebookApp]  or http://127.0.0.1:8888/?token=1234567890
[I 22:51:29.176 NotebookApp] Use Control-C to stop this server and shut down all kernels (twice to skip confirmation).
[C 22:51:29.182 NotebookApp]

    To access the notebook, open this file in a browser:
        file:///Users/alec/Library/Jupyter/runtime/nbserver-11401-open.html
    Or copy and paste one of these URLs:
        http://localhost:8888/?token=1234567890
     or http://127.0.0.1:8888/?token=1234567890
```

Now you can open your browser and check - it should work now.

![Jupyter Notebook file browser in Firefox](./1.png)

Well, let's add support for ruby. Install the `iruby` gem

```
❯ gem install iruby
Building native extensions. This could take a while...
Successfully installed iruby-0.7.4
1 gem installed
```

Then add it to Jupyter

```bash
❯ iruby register --force
```

That's it. Just restart Jupyter, and now you can run ruby code.

![The New menu in Jupyter with a Ruby 3.1.3 kernel next to Python 3](./2.png)

Let's try to write something in ruby

![A Ruby notebook cell running puts "Hello world" and printing Hello world](./3.png)

Well, it works! Awesome :)
