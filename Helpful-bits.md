 # Some tips you might find helpful

## Setting up a multi-column space using [NrrwRgn](https://github.com/chrisbra/NrrwRgn)

> Add this to your .vimrc

```
" Narrowing Mode
let g:nrrw_topbot_leftright = 'botright'
let g:nrrw_rgn_vert = 1
let g:nrrw_rgn_protect = 'n'
let g:nrrw_rgn_update_orig_win = 1
let g:nrrw_rgn_resize_window = 'relative'
let g:nrrw_rgn_rel_min: 50
```

Once you invoked `:NR` a few times you have to do some cleanup. I found <kbd>CONTROL</kbd>+<kbdw></kbd>, <kbd>=</kbd> to be quite helpful. Make sure you don't navigate to the main buffer using <kbd>CONTROL</kbd>+<kbd>W</kbd> (arrow keys). That'll mess up the new buffers. Always use <kbd>CONTROL</kbd>+<kbd>W</kbd>, <kbd>1</kbd>, <kbd>CONTROL</kbd>+<kbd>W</kbd> to go back to the main buffer.


