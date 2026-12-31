cmake_minimum_required (VERSION 3.10)

message ("-- Configuring completions")

install (FILES timew-completion.bash DESTINATION share/bash-completion/completions RENAME timew)
install (FILES timew.zsh DESTINATION share/zsh/site-functions RENAME _timew)
install (FILES timew.fish DESTINATION share/fish/vendor_completions.d)
