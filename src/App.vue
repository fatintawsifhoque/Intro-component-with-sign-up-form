<template>
  <section class="min-h-screen bg-[#FF7978] flex items-center justify-center p-4">
    <div class="bg-white rounded-2xl shadow-xl w-full max-w-md overflow-hidden">
    
      <div class="bg-[#5E48E8] text-white py-3 text-center">
        Try it free 7 days then $20/mo. thereafter
      </div>

     
      <div class="p-8 text-center">
        <h1 class="text-3xl font-bold text-gray-800">Learn to code by watching others</h1>
        <p class="mt-2 text-gray-600">
          See how experienced developers solve problems in real-time. 
          Watching scripted tutorials is great, but understanding how developers think is invaluable.
        </p>
      </div>

    
      <form @submit.prevent="handleSubmit" class="p-8">
      
        <div class="mb-4">
          <input
            type="text"
            v-model="firstName"
            placeholder="First Name"
            :class="`w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#5E48E8] ${
              errors.firstName ? 'border-[#FF4C4C]' : 'border-gray-300'
            }`"
          />
          <p v-if="errors.firstName" class="text-[#FF4C4C] text-sm mt-1">{{ errors.firstName }}</p>
        </div>

     
        <div class="mb-4">
          <input
            type="text"
            v-model="lastName"
            placeholder="Last Name"
            :class="`w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#5E48E8] ${
              errors.lastName ? 'border-[#FF4C4C]' : 'border-gray-300'
            }`"
          />
          <p v-if="errors.lastName" class="text-[#FF4C4C] text-sm mt-1">{{ errors.lastName }}</p>
        </div>

      
        <div class="mb-4">
          <input
            type="email"
            v-model="email"
            placeholder="Email Address"
            :class="`w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#5E48E8] ${
              errors.email ? 'border-[#FF4C4C]' : 'border-gray-300'
            }`"
          />
          <p v-if="errors.email" class="text-[#FF4C4C] text-sm mt-1">{{ errors.email }}</p>
        </div>

      
        <div class="mb-6">
          <input
            type="password"
            v-model="password"
            placeholder="Password"
            :class="`w-full px-4 py-3 rounded-lg focus:outline-none focus:ring-2 focus:ring-[#5E48E8] ${
              errors.password ? 'border-[#FF4C4C]' : 'border-gray-300'
            }`"
          />
          <p v-if="errors.password" class="text-[#FF4C4C] text-sm mt-1">{{ errors.password }}</p>
        </div>

     
        <button
          type="submit"
          class="w-full bg-[#48C9B0] hover:bg-[#3DB39E] text-white font-bold py-3 rounded-lg transition duration-200"
        >
          CLAIM YOUR FREE TRIAL
        </button>

        <p class="mt-4 text-center text-gray-600 text-sm">
          By clicking the button, you are agreeing to our
          <a href="#" class="text-[#5E48E8] hover:underline">Terms and Services</a>
        </p>
      </form>
    </div>
  </section>
</template>

<script>
export default {
  data() {
    return {
      firstName: '',
      lastName: '',
      email: '',
      password: '',
      errors: {
        firstName: '',
        lastName: '',
        email: '',
        password: '',
      },
    };
  },
  methods: {
    handleSubmit() {
   
      this.errors = {
        firstName: '',
        lastName: '',
        email: '',
        password: '',
      };

      let isValid = true;

 
      if (!this.firstName.trim()) {
        this.errors.firstName = 'First Name cannot be empty';
        isValid = false;
      }

      if (!this.lastName.trim()) {
        this.errors.lastName = 'Last Name cannot be empty';
        isValid = false;
      }

      const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
      if (!this.email.trim()) {
        this.errors.email = 'Email Address cannot be empty';
        isValid = false;
      } else if (!emailRegex.test(this.email)) {
        this.errors.email = 'Looks like this is not an email';
        isValid = false;
      }

      if (!this.password.trim()) {
        this.errors.password = 'Password cannot be empty';
        isValid = false;
      }

      if (isValid) {
       
        console.log('Form submitted successfully');
     
        alert('Form submitted successfully!');
      }
    },
  },
};
</script>