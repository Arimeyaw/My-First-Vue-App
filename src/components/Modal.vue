<template>
  <div class="backdrop" @click.self="closeModal">
        <div class="modal" :class="{sale: theme === 'sale'}">
            <slot></slot>
            <div class="actions">
             <slot name="links"></slot>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    props:['theme'],

    methods:{
        closeModal(){
            this.$emit('close')
        }
    }
}
</script>

<style >
.modal{
    width: 400px;
    background: orange;
    margin: 100px auto;
    padding: 20px;
    border-radius: 10px;
}
.backdrop{
    top: 0;
    position: fixed;
    width: 100%;
    height: 100%;
    background-color: rgba(0, 0, 0, 0.5);
}
.modal h1{
    color: whitesmoke;
    border: none;
}
.modal p{
    font-weight: bold;
}
.modal .actions {
    text-align: center;
    margin: 30px 0 10px 0;
}
.modal .actions a{
    color: #333;
    padding: 8px;
    border: 1px solid #eee;
    border-radius: 10px;
    margin: 10px;
    text-decoration: none;

}
.modal.sale {
    background-color: crimson;
    color: white;

}

.modal.sale h1{
    color: white;
}
.modal.sale .actions{
    color: white;
}
.modal.sale .actions a{
    color: white;
}
</style>