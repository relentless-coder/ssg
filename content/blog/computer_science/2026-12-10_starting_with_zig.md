# Starting my reverse-proxy project in zig

I was struggling too much with C when it came to parsing entire HTTP/1.1 request/response, to keep track of boundaries in the raw http buffer. It was getting in the way, so I thought I'd give zig a try, and I've been having so much fun with it.

I really enjoyed working with C when I was building my [general purpose heap allocator](https://github.com/relentless-coder/maro_malloc) in C, the pointer arithmetic was such an adventure, but somehow that didn't translate the same when working on a revere proxy, maybe it;s the protocol parsing, I'll be honest that's the only part that was tedious. Anyhoo, since I am a newbie with C, it's probably a skill issue. I'll definitely pick my next project in C, I'd pick something that doesn't involve protocol parsing, maybe a KV Store.

So yeah, i started [networ_dalaal](https://github.com/relentless-coder/network_dalaal) in zig and so far it's been really fun. It's not just the slices, it's also the ability to trim, split, findIndexOf on a string. This modernity has helped bring my focus back on the original goal of this project, understand the workings of a reverse proxy like nginx.

All right, bye.
