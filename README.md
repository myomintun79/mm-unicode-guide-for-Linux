# mm-unicode-guide-for-Linux
This is Myanmar Unicode Installation Guide for Linux

# Keymagic 3.xxx
https://github.com/thantthet/keymagic-3/releases/ \
https://github.com/thantthet/keymagic-3

# LibreOffice မှာ Pyidaungsu (ပြည်ထောင်စု) Font ကို Default Font အဖြစ် သတ်မှတ်ထားခြင်း
1. LibreOffice Writer ကိုဖွင့်ပါ။ \
2. Menu မှ Tools → Options ကိုသွားပါ။ \ 
3. ဘယ်ဘက် Menu မှ LibreOffice Writer → Basic Fonts (Western) ကိုရွေးပါ။ \ 
4. Font တွေကို Pyidaungsu ပြောင်းပါ။

# Keymagic
  Download ibus-keymagic and install it\
  sudo dpkg -i ibus-keymagic*.deb

# Keyboard Layout
  Download Pyidaungsu MM.km2\
  mkdir ~/.keymagic\
  cp -r .km2 ~/.keymagic\
  ibus-daemon -rdx\
  ibus-setup &\
  ibus-daemon -rdx
  
# Fonts  
  Download and install Pyidaungsu font

# Acknowledgement
https://github.com/thantthet/keymagic \
https://sourceforge.net/projects/ubuntumm/files/ibus-keymagic/ \
https://keymagic.net/installation/linux/ \
https://github.com/kokoye2007/ibus-keymagic \
https://github.com/naingyeminn/mm-kb
  
