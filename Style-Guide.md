### Style Guide

<sub>**The goal is to write code that humans can read**</sub>

+ *All components **must** use Composition API* 

+ All components **must** utilize the syntax outlined in the Script Setup RFC*

+ *Always use semantic (**Read: Easily Understood**) variable names*

#### Import Order:

1. Anything imported from vue
2. Composables
3. 3rd Party components
4. Custom components 
5. Anything else 

### Emits

Events emitted by a component should be outlined in the array passed to ```defineEmit```

### DRY

Where ever possible, care should be taken to ensure code that is used more than once is abstracted into a component / composable / helper function  
