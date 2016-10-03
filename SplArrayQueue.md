The SplStack class provides the main functionalities of a stack implemented using a doubly linked list and the iterator mode is based on FIFO (First In First Out).

## Namespace
```php
O2System\Spl\Datastructures
```

## Class
```php
O2System\Spl\Datastructures\SplArrayQueue
```

## Usage Example
```php
use O2System\Spl\Datastructures\SplArrayQueue;

$vehicles = new SplArrayQueue();
$vehicles->push( 'Ferrari' );
```

## Methods Reference

### `SplArrayQueue::__construct`
O2System\Spl\Datastructures\SplArrayQueue class constructor.
> see: http://php.net/manual/en/class.splqueue.php

##### Parameter
| Parameter | type | Requirement | Description |
| --------- | ---- | ----------- | ----------- |
| `$queue` | `array` | **optional** | *initial array* |

##### Return
| Type  | Description |
| ----- | ----------- |
| `SplArrayQueue ` | *Returns an SplArrayQueue object on success.* |

#### Example
```php

$vehicles = new SplArrayQueue ( [ 
                'Ferrari',
                'Porsche' 
            ] );
```

### `SplArrayQueue::isEmpty`
Checks if the array storage is empty.

##### Return
| Type  | Description |
| ----- | ----------- |
| `bool` | *Returns TRUE if the array storage is empty.* |

#### Example
```php

if( $vehicles->isEmpty() ) 
{
    // if the array storage is empty
}
```
---