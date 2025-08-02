<script>
import { loadStripe } from '@stripe/stripe-js';
import { PUBLIC_STRIPE_KEY } from '$env/static/public';
import {goto} from "$app/navigation";

    console.log({PUBLIC_STRIPE_KEY});

    let {children, ...props} = $props();
    async function onclick(){
        try{
const stripe = await loadStripe(PUBLIC_STRIPE_KEY);
    

    const response = await fetch("/api/checkout", {
        method: "POST",
        headers: {
            "content-Type": "application/application"
        }
    })

    const {sessionId} = await response.json();
    await stripe.redirectToCheckout({sessionId});
        } catch(error){
         goto("checkout/failure")
        }
     
}
</script>

<button {...props}{onclick} >{@render children()}</button>

<style>
button{
    margin-top: 30px;
    background-color: black;
border: 3px solid whitesmoke;
    color:whitesmoke;
    padding:20px 24px;
    font-style: normal;
    font-size: 22px;
    text-transform: uppercase;
    transition: all 0.3;
}

button:hover{
background-color: antiquewhite;
color: black;
}

</style>