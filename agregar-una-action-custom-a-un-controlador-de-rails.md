Si se requiere una «action» adicional a las que vienen en rails (las de REST), no basta sólo con agregarla al controlador y a routes. Se necesita agregarla también agregarla en ability dado permisos a los usuarios como si fuera una acción más.

En mi caso, quería agregar a UserController, pero daba «redirect loop» si mantenía before_filter y load_and_authorize_resource al principio del controlador. 

El problema era que necestaba también darle permisos.

routes.rb
resources :users do
...
# TODO ¿También funciona con? :
				#get 'verificar_expediente_de_colaborador', :on => :collection
				get('verificar_expediente_de_colaborador', 
					:to => 'users#verificar_expediente_de_colaborador',
					:as => :verificar_expediente_de_colaborador,
					:on => :collection)

ability.rb
can :verificar_expediente_de_colaborador, User

users_controller.rb (y agregué la acción y...)
before_filter :authenticate_user!, :except => [:new, :create, :verificar_expediente_de_colaborador]