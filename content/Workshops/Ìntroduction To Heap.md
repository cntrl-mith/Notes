---
aliases:
- 
draft: true
tags:
- Workshops
---
>[!Question] Assuming the Tcache is full, and the fastbin has stored a free chunk. If there's a memalloc process, it'll prioritise Tcache and take a chunk from there. Does Tcache then take a chunk from fastbin now that it's not empty?
>No, the free chunks once stored generally don't move again.

process virtual memory layout's higher and lower virtual addresses don't really mean anything that's just the structure.