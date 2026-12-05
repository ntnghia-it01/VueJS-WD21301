<script setup>
import {reactive, onMounted, onUpdated} from 'vue';
import axios from 'axios';
import {useSessionStorage} from '@vueuse/core';
import Cookies from 'universal-cookie';

const cartSession = useSessionStorage("cart", []);

const cookies = new Cookies(null, {path: '/'});

const state = reactive({
  cart: [],
  form: {
    name: '',
    phone: '',
    address: ''
  }
})

const getProdInCart = async () =>{
  try{
    let products = [];
    // Duyệt qua tất cả phần tử ở session để lấy từng sản phẩm theo id đã lưu
    // Khi hiển thị sản phẩm ở giỏ hàng đã thêm
    // - Sản phẩm đã thêm trước đó đủ số lượng nhưng đến khi xem giỏ hàng sản phẩm đã bị user khác mua
    //    => Số lượng trong kho không còn đủ
    // - Sản phẩm đã thêm trước đó trạng thái đang active nhưng khi xem sản phẩm ở giỏ hàng thì admin đã
    //    cập nhật trạng thái mới => Sản phẩm không còn được kinh doanh nữa

    for(let cart of cartSession.value){
      const responseData = await axios({
        method: 'GET',
        url: `http://localhost:3000/products/${cart.id}`
      });

      if(responseData.data != null){
        products = [
          ...products,
          {
            ...responseData.data,
            quantityCart: cart.quantity
          }
        ]
      }
    }

    state.cart = products;
  }catch(e){
    console.error(e);
  }
}

onMounted(()=>{
  getProdInCart();
});

// Event này sẽ được kích hoạt khi state thay đổi
onUpdated(()=>{
  // Dùng để cập nhật lại session khi user thay đổi số lượng sản phẩm
  console.log("update");
  if(state.cart.length > 0){
    let sessionNew = [];
    for(let cart of state.cart){
      sessionNew = [
        ...sessionNew,
        {id: cart.id, quantity: Number(cart.quantityCart)}
      ]
    }

    cartSession.value = sessionNew;
  }
});

// Xoá sản phẩm khỏi giỏ hàng lưu ở session
const onDelete = (prodId) => {
  // filter => để tạo ra một danh sách mới theo điều kiện
  // danh sách mới này sẽ không chứa sản phẩm có id là prodId
  // cập nhật vào state để có giá trị mới nhất

  const confirmDelete = confirm("Ban co muon xoa san pham khoi gio hang khong?");

  if(!confirmDelete) return;

  state.cart = state.cart.filter(item => {
    return item.id != prodId;
  });
}

const userOrder = async () => {
  try{
    // Lấy user ở cookie
    const userId = cookies.get("USER_ID");
    // Lấy thông tin sản phẩm mới nhất ở json-server
    //    từ danh sách sản phẩm trong session 
    let products = [];
    let checkError = false;
    for(let cart of cartSession.value){
      const responseData = await axios({
        method: 'GET',
        url: `http://localhost:3000/products/${cart.id}`
      });

      if(responseData.data != null){
        // Sản phẩm lưu trong giỏ hàng đã ngừng bán
        if(responseData.data.status != 'ACTIVE'){
          checkError = true;
        }
        // Số lượng sản phẩm cần mua lớn hơn số lượng đang được lưu trữ
        if(responseData.data.quantity < cart.quantity){
          checkError = true;
        }
        products = [
          ...products,
          {
            ...responseData.data,
            quantityCart: cart.quantity
          }
        ]
      }
    }

    // Thông báo nếu có vấn đề
    // Nếu có bất kỳ sản phẩm nào ngừng bán hoặc không đủ số lượng 
    if(checkError){
      const confirmOrder = confirm("Có một vài sản phẩm không thể đặt. Bạn có đồng ý đặt các sản phẩm khả dụng còn lại không?");
      // Nếu không đồng ý đặt các sản phẩm có thể đặt ngưng không làm gì cả
      if(!confirmOrder) return;
    }
    // Thêm vào giỏ hàng với cấu trúc sau
    let totalAmount = 0;
    let orderItems = [];

    products.forEach(item=>{
      console.log(item);
      if(item.status == 'ACTIVE' && item.quantity >= item.quantityCart){
        totalAmount += item.quantityCart * item.price;
        orderItems = [
          ...orderItems,
          {
            "title": item.title,
            "price": item.price,
            "quantity": item.quantityCart
          }
        ]
      }
    });

    const orderData = {
      "userId": userId,
      "address": `${state.form.name}, ${state.form.phone}, ${state.form.address}`,
      "totalAmount": totalAmount,
      "status": 1,
      "createdAt": (new Date()).toLocaleString(),
      "updatedAt": (new Date()).toLocaleString(),
      "items": orderItems
    };

    const responseData = await axios({
      method: 'POST',
      url: 'http://localhost:3000/orders',
      headers: {
        'Content-Type': 'application/json'
      },
      data: JSON.stringify(orderData)
    });

    if(responseData.status == 201){
      alert("Đặt hàng thành công");
    }else{
      alert("Đặt hàng thất bại");
    }
  }catch(e){
    console.error(e)
    alert("Đặt hàng thất bại");
  }
}
</script>

<template>
  <div class="container">
        <h1 class="mt-3 mb-3">Danh sách sản phẩm trong giỏ hàng</h1>
        <table class="table">
            <thead>
                <tr>
                    <th scope="col">STT</th>
                    <th scope="col">Thông tin sản phẩm</th>
                    <th scope="col">Số lượng</th>
                    <th scope="col">Tổng giá</th>
                    <th scope="col"></th>
                </tr>
            </thead>
            <tbody>
                <tr v-for="(item, index) in state.cart" :key="item.id">
                    <th scope="row">{{ index + 1 }}</th>
                    <td>
                      <h4>{{ item.title }}</h4>
                      <p>Giá bán: {{ item.price }}</p>
                      <small v-if="item.quantity < item.quantityCart" class="text-warning">
                         Sản phẩm trong kho không đủ hàng số lượng còn lại ({{ item.quantity }})
                      </small>
                      <small v-if="item.status != 'ACTIVE'" class="text-warning">
                         Sản phẩm ngừng kinh doanh
                      </small>
                    </td>
                    <td>
                      <input v-model="item.quantityCart" type="email" class="form-control">
                    </td>
                    <td>
                      <p class="text-danger">{{ item.quantityCart * item.price }}</p>
                    </td>
                    <td>
                      <button @click="onDelete(item.id)" class="btn btn-danger">Xoá</button>
                    </td>
                </tr>
            </tbody>
        </table>

        <div class="offset-3 col-6">
          <div class="mb-3">
            <label for="exampleFormControlInput1" class="form-label">Họ và tên người nhận</label>
            <input v-model="state.form.name" type="text" class="form-control">
          </div>

          <div class="mb-3">
            <label for="exampleFormControlInput1" class="form-label">Số điện thoại</label>
            <input v-model="state.form.phone" type="text" class="form-control">
          </div>

          <div class="mb-3">
            <label for="exampleFormControlInput1" class="form-label">Địa chỉ nhận hàng</label>
            <input v-model="state.form.address" type="text" class="form-control">
          </div>

          <button @click="userOrder" class="btn btn-primary">Đặt hàng</button>
        </div>  
    </div>
</template>

<style scoped></style>
