**ubuntu ZSH **
https://linuxhint.com/install_zsh_shell_ubuntu_1804/


**Mouse Active**
link : https://help.ubuntu.com/community/SynapticsTouchpad
sudo apt install gconf2

gconftool-2 --set --type boolean /desktop/gnome/peripherals/touchpad/touchpad_enabled true

 sudo rmmod i2c_hid

  sudo modprobe i2c_hid

**extend ::ActiveSupport::Concern**

When you call extend ActiveSupport::Concern it will look for a ClassMethods inner-module and will extend your 'host' class with that. Then it will provide you with an "included" method which you can pass a block to:

included do some_function end

The included method will be run within the context of the included class. If you have a module that requires functions in another module, ActiveSupport::Concern will take care of the dependencies for you.

**accepts_nested_attributes_for :author, :pages**

https://api.rubyonrails.org/classes/ActiveRecord/NestedAttributes/ClassMethods.html

Nested attributes allow you to save attributes on associated records through the parent. By default nested attribute updating is turned off and you can enable it using the #accepts_nested_attributes_for class method. When you enable nested attributes an attribute writer is defined on the model.

The attribute writer is named after the association, which means that in the following example, two new methods are added to your model:

author_attributes=(attributes) and pages_attributes=(attributes).