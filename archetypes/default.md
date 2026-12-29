+++
author = "elkrot"
title = "{{ replace .File.ContentBaseName `-` ` ` | title }}"
date = {{ .Date }}
description = ""
category = ""
tags = []
draft = true
image = ""
+++

{{ "<!--more-->" | safeHTML }}

![Image](image.jpg "image title")