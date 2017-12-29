1. LiveData setValue() vs postValue(): To change the data inside LiveData, we can use the setValue method from a main thread or postValue from a background thread. If we call postValue multiple times before the main thread executed a posted task, only the last value will be dispatched.

2. 
