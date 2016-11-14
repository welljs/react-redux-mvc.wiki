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

**static actions:Object** - объект с действиями, которые потом можно будет исполнять (`dispatch`) при помощи метода `action()`
```javascript

//actions.js
import {createAction} from 'easy-redux';
const initialState = {
	name: '',
	age: null
};
export const updateState = createAction('updateState', {
	storeKey: 'user',
	initialState,
	action: (prop, value) => ({prop, value}),
	handler: (state, {prop, value}) => Object.assign(state, {prop, value});
});

//controller.js
import {Controller as BasicController} from 'react-redux-mvc';
import {updateState} from './actions';

export default class ProfileController extends BasicController {
    static actions: {
		updateState
	};

    //controller boody
}

```

**onInit(cb:Function)** - должен вернуть функцию, которая вызовется, при инициализации для выполнения передаваемой функции `cb`, до того, как компонент отрендерится.

```javascript 
import {Controller as BasicController} from 'react-redux-mvc';

export default class ProfileController extends BasicController {
    onInit = (cb) => {
	    setTimeout(() => {
		    cb(); // только после этого первый раз отрендерится компонента
	    }, 1000);
    };

    //controller boody
}
```

**action(action:String:Function, args:Any )**  - исполняет (`dispatch action`) действие находя его в объекте `this.actions` по ключу `action`, или если `typeof action === 'function'` исполняет эту функцию. В этом случае не обязательно чтобы она присутствовала в `this.actions`

```javascript 
//controller.js
import {Controller as BasicController} from 'react-redux-mvc';
import {updateState} from './actions';

export default class ProfileController extends BasicController {
    update () {
	    this.action(updateState, {name: 'John', age: 23});
    }
}

```

**componentWillReceiveProps(currentProps:Object, nextProps:Object)**  - вызывается перед тем, как в присоединенной компоненте вызовется аналогичный метод. Позволяет подготовить контроллер к смене данных в `store` 

```javascript
import {Controller} from 'react-redux-mvc';
import MyModel from './my-model';

class MyController extends Controller {
	componentWillReceiveProps (currentProps, nextProps) {
		this.model.update(nextProps);
	}
}
```

**getGlobalState()** - возвращает состояние глобального `store`

**dispatch()** - ссылка на `dispatch` из глобального `store`

**getState(prop:String)** - возвращает значение из store[storeKey]

----------

Следующие 4 метода работаю только если к контроллеру привязана модель

```javascript
import {Controller} from 'react-redux-mvc';
import MyModel from './my-model';

class MyController extends Controller {
	constructor () {
		super(MyModel); //привязка модели
	}	
}
```

**getWaiting()** - возвращает внутренний объект `__waiting` модели, если к контроллеру привязана модель

**isWaiting(actionName)** - возвращает true если асинхронное действие (`async action`) `actionName `находится в режиме ожидания *

**getFailed()** - возвращает внутренний объект `__failed` модели, если к контроллеру привязана модель

**isFailed(actionName)** - возвращает true если асинхронное действие (`async action`) `actionName `выполнено с ошибкой *


*Всего у асинхронного действия есть два режима: `waiting`, `failed`, а если не установлен ни тот ни другой, значит действие успешно выполнено.  Более подробно в `easy-redux`;
