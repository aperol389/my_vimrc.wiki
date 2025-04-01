                                                                                                    
set nu                                                                                              
                                                                                                    
syntax on                                                                                           
                                                                                                    
set tabstop=4                                                                                       
set shiftwidth=4                                                                                    
set expandtab                                                                                       
                                                                                                    
inoremap ( ()<ESC>i                                                                                 
inoremap [ []<ESC>i                                                                                 
inoremap { {}<ESC>i                                                                                 
inoremap < <><ESC>i                                                                                 
inoremap " ""<ESC>i                                                                                 
inoremap ' ''<ESC>i                                                                                 
                                                                                                    
setlocal list                                                                                       
set listchars=tab:>~,trail:.                                                                        
                                                                                                    
highlight ColorColumn ctermbg=red                                                                   
set colorcolumn=100                                                                                 
                                                                                                    
set hlsearch