# 1st :  Not Authorized to do this action
rails c
links : https://www.learneroo.com/modules/137/nodes/767

required gem : https://github.com/varvet/pundit

apladb 'localhost'

Query:*********
console > User.create(name: 'don', email: 'don@gmaill.com', password: 'test', password_confirmation: 'test')


AccessRule.create("additional_conditions": ["create_permission?"] , "entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")

AccessRule.create("additional_conditions": ["create_permission?"] , "entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")

AccessRule.create("entity": "analytic_user_permission" , "action":"create" , "user_role_id": "5c8a261fefb3a077a500000b")

AccessRule.where(:action=>"create",:entity=>"analytic_user_permission")

AccessRule.where(:action=>"create",:entity=>"analytic_user_permission").count

User.where(:_id=>"5cac9cba098f6b345100002c").first.user_roles.to_a

User.find('5cac9cba098f6b345100002c').user_roles.count

User.find('5cac9cba098f6b345100002c').user_roles.to_a

find particular column records where user_id 

ap User.find('5c8a261fefb3a077a500000d').user_role_ids