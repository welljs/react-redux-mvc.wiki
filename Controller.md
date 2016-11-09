**Controller**
===

Контроллер служит для того, чтобы обеспечить взаимосвязь между частями компоненты model, view (react component) и другими, если они есть. 
Из коробки, контроллер имеет прямой доступ к redux-store, выполняет действия (`dispatch actions`), позволяет до первого рендера  присоединенной react-компоненты выполнить асинхронные действия, а также может быть расширен пользовательскими методами.

API
---
**static storeKey:String**  - свойство в `store` - с которым будет работать контроллер

**static propTypes:Object** - описание типов компоненты. Для работы с данными и их типами, такую информацию для удобства можно держать в файле модели. Например

```javascript 
//model.js
import {Model as BasicModel} from 'react-redux-mvc';
import {PropTypes} from 'react';

const {number, string, bool, shape} = PropTypes;
export const userShape = {
	name: shape({
		first: string.isRequired,
		last: string
	}).isRequired,
	age: number.isRequired,
	department: string,
	email: string,
	phone: string
};

export const modelShape = {
	userData: shape(userShape),
	error: string
};

export default class UserModel extends BasicModel {
	//model body
}


//controller.js
import {PropTypes} from 'react';
import {Controller as BasicController} from 'react-redux-mvc';
import {userShape} from './model';

export default class LoginPageController extends BasicController {
	static propTypes = {
		user: PropTypes.shape(userShape)
	};
	//controller boody
}
```

**static connectedState:Array** - Позволяет контроллеру получить доступ к другим полям `store`

```javascript
export default class LoginPageController extends BasicController {
	static connectedState = ['document', 'routing'];
	//controller boody
}	
```

Это равнозначно записи `react-redux`:

```javascript
@connect(state => ({
	document: state.document,
	routing: state.routing
}))
```

Можно обратиться ко вложенному свойству, например к `routing.location`;

```javascript
export default class LoginPageController extends BasicController {
	static connectedState = ['routing.location:myLocation'];
	//controller boody
}	
```

В `react-redux` это будет выглядеть так:

```javascript
@connect(state => ({
	myLocation: state.routing.location
}))
```

**static actions:Object** - объект с действиями. 


**onInit(cb:Function)**

**action(action:String:Function, args:Any )** 

**componentWillUpdate (currentProps:Object, nextProps:Object)** 
getGlobalState
dispatch