# Product-page-
Projeto senai 
[12/08, 21:35] Meta AI: Aqui está um exemplo de código para uma página de produto em JavaScript, utilizando React:

ProductPage.js
import React, { useState, useEffect } from 'react';
import ProductDetails from './ProductDetails';
import ProductImage from './ProductImage';
import ProductReviews from './ProductReviews';

const ProductPage = ({ productId }) => {
  const [product, setProduct] = useState({});
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchProduct = async () => {
      try {
        const response = await fetch(`https://api.example.com/products/${productId}`);
        const data = await response.json();
        setProduct(data);
      } catch (error) {
        setError(error);
      } finally {
        setLoading(false);
      }
    };
    fetchProduct();
  }, [productId]);

  if (loading) {
    return <div>Carregando...</div>;
  }

  if (error) {
    return <div>Erro: {error.message}</div>;
  }

  return (
    <div>
      <ProductImage imageUrl={product.imageUrl} />
      <ProductDetails product={

[12/08, 21:35] Meta AI: Aqui está um exemplo de código para uma página de produto em JavaScript, utilizando React:

ProductPage.js
import React, { useState, useEffect } from 'react';
import ProductDetails from './ProductDetails';
import ProductImage from './ProductImage';
import ProductReviews from './ProductReviews';

const ProductPage = ({ productId }) => {
  const [product, setProduct] = useState({});
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchProduct = async () => {
      try {
        const response = await fetch(`https://api.example.com/products/${productId}`);
        const data = await response.json();
        setProduct(data);
      } catch (error) {
        setError(error);
      } finally {
        setLoading(false);
      }
    };
    fetchProduct();
  }, [productId]);

  if (loading) {
    return <div>Carregando...</div>;
  }

  if (error) {
    return <div>Erro: {error.message}</div>;
  }

  return (
    <div>
      <ProductImage imageUrl={product.imageUrl} />
      <ProductDetails product={product} />
      <ProductReviews productId={productId} />
    </div>
  );
};

export default ProductPage;

ProductDetails.js
import React from 'react';

const ProductDetails = ({ product }) => {
  return (
    <div>
      <h1>{product.name}</h1>
      <p>{product.description}</p>
      <p>Preço: {product.price}</p>
    </div>
  );
};

export default ProductDetails;

ProductImage.js
import React from 'react';

const ProductImage = ({ imageUrl }) => {
  return (
    <img src={imageUrl} alt="Product Image" />
  );
};

export default ProductImage;

ProductReviews.js
import React, { useState, useEffect } from 'react';

const ProductReviews = ({ productId }) => {
  const [reviews, setReviews] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchReviews = async () => {
      try {
        const response = await fetch(`https://api.example.com/products/${productId}/reviews`);
        const data = await response.json();
        setReviews(data);
      } catch (error) {
        setError(error);
      } finally {
        setLoading(false);
      }
    };
    fetchReviews();
  }, [productId]);

  if (loading) {
    return <div>Carregando...</div>;
  }

  if (error) {
    return <div>Erro: {error.message}</div>;
  }

  return (
    <div>
      <h2>Avaliações</h2>
      {reviews.map(review => (
        <div key={review.id}>
          <p>{review.text}</p>
          <p>Avaliação: {review.rating}</p>
        </div>
      ))}
    </div>
  );
};

export default ProductReviews;

Esse exemplo demonstra como criar uma página de produto que exibe detalhes do produto, imagem e avaliações. Ele utiliza o hook `useState` para gerenciar o estado do componente e o hook `useEffect` para fazer requisições à API.
