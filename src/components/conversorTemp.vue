<template>
    <section class="card">
        <div class="card-header">
            <header>
                <h4>Conversor de Temperatura</h4>
            </header>
        </div>

        <div class="card-body">
            <form>
                <div class="form-group">
                    <label for="celsius">Ingrese temperatura: °C</label>
                    <input
                        id="celsius"
                        type="number"
                        class="form-control"
                        v-model.number="celsius"
                    >
                </div>
            </form>
        </div>
        <div class="form-group">
            <p :class="getRowClass()">Temperatura en °F: {{ fahrenheit }}</p>
            <p :class="getRowClass()">Temperatura en °K: {{ kelvin }}</p>
        </div>   
    </section> 
    
    <section class="card">
        <div class="card-header">
            <header>
                <h4>Preguntas Parcial</h4>
            </header>
        </div>
        <br>
        <p>Pregunta 1: C</p>
        <p>Pregunta 2: C</p>
        <p>Pregunta 3: A</p>
    </section>
</template>

<script>
    export default {
        name: 'ConversorTemp',
        data() {
            return {
                celsius: '',
                fahrenheit: '',
                kelvin: ''
            };
        },

        computed: {
            fahrenheit(){
                if(this.celsius !== ''){
                    this.fahrenheit = (this.celsius * 1.8) + 32
                } else {
                    this.fahrenheit = ''
                }
                return this.fahrenheit
            },

            kelvin(){
                if(this.celsius !== ''){
                    this.kelvin = (this.celsius + 273.15)
                } else {
                    this.kelvin = ''
                }
                return this.kelvin
            }
        },

        methods: {
            getRowClass(){
                if(this.celsius === ''){
                    return '';
                }else if(this.celsius <= 0){
                    return 'textoAzul';
                } else if(this.celsius > 0 && this.celsius < 15){
                    return 'textoMagenta';
                } else {
                    return 'textoRojo';
                }
            }
        },
    };
</script>

<style scoped>
#boton {
  background-color: rgb(224, 188, 214);
  color: rgb(100, 15, 15);
  border-color: rgb(100, 15, 15);
  font-weight: bold;
}

.card-header{
 color: rgb(100, 15, 15);
 background-color: rgb(224, 188, 214);
}

p{
    margin-left: 20px;
}

.textoAzul{
    color: blue
}

.textoMagenta{
    color: rgb(255, 0, 255)
}

.textoRojo{
    color: red
}
</style> 