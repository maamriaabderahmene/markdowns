# Product Variants & Subproducts Fix Specification

> **Detailed Prompt & Technical Specification for Frontend-Admin App**  
> CODTOOP-FRONTEND | frontend-admin | products-seller  
> Date: 2026-05-08

---

## 1. Context & Problem Description

### 1.1 Project Overview

This specification addresses critical bugs in the product editing functionality of the CODTOOP-FRONTEND frontend-admin application, specifically within the `products-seller` feature module. The application manages products that can have **custom variations** (like size and color) and **subproducts** (individual variants created from those custom variations). The current implementation has broken the edit flow for variants and subproducts, making it impossible to properly edit products that have custom variations and their derived subproducts.

### 1.2 Core Problem Statement

The product edit page at route `/products-normal-seller/edit/:id` has two major issues that prevent proper editing of products with custom variations and subproducts:

1. **The custom variations (`customVariations`) section and the subproducts selection section are disconnected.** When a user edits a product, the custom variations are displayed in one section, but the subproducts that should be created from selecting/deselecting those custom variation combinations are not properly shown or manageable beneath them.

2. **When submitting edits, existing subproducts are not sent with their `_id`.** This causes the backend to either create duplicates or fail to update existing records. New subproducts should be sent **without** an `_id` (they will be created), while existing subproducts **MUST** include their `_id` so the backend knows to update rather than create new ones.

> **⚠️ WARNING:** The product being edited also needs its own `_id` sent along with the update request so the backend knows which product to update.

### 1.3 What Should Happen (Expected Behavior)

The edit page should display two distinct sections in a vertical layout:

**Section A — Custom Variations (above):**  
This section shows the custom variation options defined for the product. For example, if the product has `customVariations` like `{ "taille": ["s", "l", "m"], "color": ["red", "green", "blue"] }`, this section displays those variation names and their possible values. The user can add, edit, or remove variation options and values.

**Section B — Subproducts (below):**  
This section appears directly under the Custom Variations section. It displays all possible combinations generated from the custom variations (e.g., `s/red`, `s/green`, `s/blue`, `l/red`, `l/green`, `l/blue`, `m/red`, `m/green`, `m/blue`). Each combination is shown with a checkbox allowing the user to select or deselect which subproducts should be included in the product. When the user selects a combination, a subproduct is created from that custom variation combination. When deselected, that subproduct should be removed from the product.

When the form is submitted, the system must differentiate between two types of subproducts in the payload:
- **Existing subproducts** that already have a database `_id` — these must be sent WITH their `_id` for updating
- **Newly created subproducts** that do not yet have an `_id` — these are sent without an `_id` so the backend creates new records

The product itself must also include its `_id` in the update request.

---

## 2. Data Structures

### 2.1 Product Data Structure

The product object returned from the API has the following structure (real example from database):

```json
{
  "_doc": {
    "_id": "69ef666697646556d796e04b",
    "id": "CTNPXNL0U",
    "name": "maamria jjj",
    "description": "hello world!",
    "sellerId": {
      "_id": "693920baf99bb8d35fd8f398",
      "username": "maameria_abderahman"
    },
    "customVariations": {
      "taille": ["s", "l", "m"],
      "color ": ["red", "green", "blue"]
    },
    "category": [],
    "generalCategory": 530,
    "url": "gmaiul.com",
    "products": [
      {
        "_id": "69ef666697646556d796e04f",
        "id": "CTNSP4NI07",
        "productId": "69ef666697646556d796e04b",
        "sellerId": "693920baf99bb8d35fd8f398",
        "creatorId": "69399a9009e04be9f3a6c55e",
        "variations": { "okay": "ee" },
        "images": [],
        "currentStatus": 130,
        "isStockUnTracked": false,
        "status": [
          {
            "status": 130,
            "isVisible": true,
            "_id": "69ef666697646556d796e050",
            "createdAt": "2026-04-27T13:36:38.389Z",
            "updatedAt": "2026-04-27T13:36:38.389Z"
          }
        ],
        "stocks": []
      },
      {
        "_id": "69ef666697646556d796e051",
        "id": "CTNSPCV6TG",
        "productId": "69ef666697646556d796e04b",
        "sellerId": "693920baf99bb8d35fd8f398",
        "creatorId": "69399a9009e04be9f3a6c55e",
        "variations": { "okay": "eee" },
        "images": [],
        "currentStatus": 130,
        "isStockUnTracked": false,
        "status": [
          {
            "status": 130,
            "isVisible": true,
            "_id": "69ef666697646556d796e052",
            "createdAt": "2026-04-27T13:36:38.389Z",
            "updatedAt": "2026-04-27T13:36:38.389Z"
          }
        ],
        "stocks": []
      }
    ],
    "currentStatus": 130,
    "quantity": 0
  }
}
```

### 2.2 Key Fields Explanation

| Field | Description |
|-------|-------------|
| `customVariations` | An object where each key is a variation name (e.g., `"taille"`, `"color"`) and each value is an array of possible values. These define the dimensions from which subproduct combinations are generated. |
| `products` (subproducts) | An array of subproduct objects. Each has an `_id` (MongoDB ObjectId), a `variations` object mapping variation names to specific values, and metadata like images, status, stocks. |
| `_id` vs `id` | `_id` is the MongoDB database ObjectId used for backend operations. `id` is a human-readable business identifier. When updating an existing subproduct, the `_id` MUST be sent. New subproducts that haven't been persisted yet will NOT have an `_id`. |
| `productId` | On each subproduct, this references the parent product's `_id`. |

> **Note:** Notice the trailing space in `"color "` key in the example data — this is a real data issue that matching logic must handle.

---

## 3. File Architecture & Key Paths

All files are located under:  
`/home/maamria/Desktop/legacy/CODTOOP-FRONTEND/apps/frontend-admin/src/`

### 3.1 File Map

#### Pages

| Path | Purpose |
|------|---------|
| `features/products-seller/pages/new-product-seller-page.tsx` | The **CREATE and EDIT** page for products. When accessed via `/products-normal-seller/edit/:id`, it loads the product for editing. Uses `ProductVariations` component for variant management. |
| `features/products-seller/pages/single-product-seller-page.tsx` | The **VIEW** page for a single product. Shows product overview, variations, and has an edit button navigating to the edit page. |
| `features/products-seller/pages/products-seller-page.tsx` | The **LIST** page for all products. |

#### Core Components

| Path | Purpose |
|------|---------|
| `features/products-seller/components/product-variations/product-variations.tsx` | The **MAIN** component for managing custom variations and subproduct selection. Handles: (1) defining variation options/values, (2) generating all combinations, (3) showing checkboxes for selecting/deselecting subproducts, (4) preserving `_id` for existing subproducts when matching combinations. |
| `features/products-seller/components/organisms/dialogs/sub-product-normal-seller-edit.tsx` | A **dialog** used in the single-product page for editing subproducts. Separate flow from `ProductVariations` — manages its own `customVariations` state. |
| `components/details-sub-product/details-sub-product-v2.tsx` | A **manual-entry** component for adding subproducts one at a time (used in the sub-product edit dialog). |

#### Hooks & State

| Path | Purpose |
|------|---------|
| `features/products-seller/hooks/use-product-data.ts` | Manages form data state including `customVariations`, `subProducts`, and `initialSubProducts`. |
| `features/products-seller/hooks/use-submit.ts` | Handles form submission logic. Separates subproducts into **updates** (existing with `_id`) and **creates** (new without `_id`). |
| `hooks/autocompletes-hooks/use-sub-products-v2.ts` | Manages subproduct selection state in the single-product view page. |

#### API Layer

| Path | Purpose |
|------|---------|
| `features/products-seller/api/product-normal-seller-calls.tsx` | Product CRUD: `updateProductNormalSeller`, `updateSubProductsProductNormalSeller` |
| `features/products-seller/api/sub-product-normal-seller-calls.ts` | Subproduct CRUD: `updateSubProductNormalSeller` (PUT), `registerSubProductNormalSeller` (POST) |
| `features/products-seller/api/product-normal-seller-redux.tsx` | Redux slice for product state management |

---

## 4. Current File Contents (As-Is After Previous Modifications)

### 4.1 `use-submit.ts`

```typescript
import { useState, useEffect } from "react";
import { useDispatch, useSelector } from "react-redux";
import { useNavigate } from "react-router-dom";
import {
  setProductNormalSeller,
  updateProductNormalSeller,
} from "features/products-seller/api/product-normal-seller-calls";
import {
  registerSubProductNormalSeller,
  updateSubProductNormalSeller,
} from "features/products-seller/api/sub-product-normal-seller-calls";

const useProductSubmission = (
  data: any,
  setData: any,
  isEditMode: boolean = false,
  productId?: string
) => {
  const navigate = useNavigate();
  const dispatch = useDispatch();
  const { error, isFetching, succeed } = useSelector(
    (state: any) => state.productNormalSeller
  );
  const [showError, setShowError] = useState(false);
  const [hasSubmitted, setHasSubmitted] = useState(false);

  const normalizeSubProductsForCompare = (subProducts: any[] = []) =>
    subProducts.map((subProduct: any) => ({
      _id: subProduct?._id || null,
      idTemp: subProduct?.idTemp || null,
      variations: subProduct?.variations || {},
      images: Array.isArray(subProduct?.images) ? subProduct.images : [],
    }));

  const hasSubProductsChanges = (initialSubProducts: any[] = [], currentSubProducts: any[] = []) => {
    const initial = normalizeSubProductsForCompare(initialSubProducts);
    const current = normalizeSubProductsForCompare(currentSubProducts);

    if (initial.length !== current.length) return true;

    const getIdentifier = (item: any) => item._id || item.idTemp;
    const initialMap = new Map(initial.map((item) => [getIdentifier(item), item]));

    return current.some((item) => {
      const identifier = getIdentifier(item);
      if (!identifier || !initialMap.has(identifier)) return true;
      const initialItem = initialMap.get(identifier);
      return (
        JSON.stringify(initialItem?.variations || {}) !== JSON.stringify(item.variations || {}) ||
        JSON.stringify(initialItem?.images || []) !== JSON.stringify(item.images || [])
      );
    });
  };

  const areSubProductsEqual = (a: any, b: any) =>
    JSON.stringify(a?.variations || {}) === JSON.stringify(b?.variations || {}) &&
    JSON.stringify(Array.isArray(a?.images) ? a.images : []) ===
      JSON.stringify(Array.isArray(b?.images) ? b.images : []);

  const getSubProductIdentifier = (subProduct: any): string | null => {
    return subProduct?._id || subProduct?.idTemp || null;
  };

  const handleSubmitNewProduct = async () => {
    if (data?.subProducts?.length) {
      const allSubProductsValid = data.subProducts.some(
        (e: any) => e.isValid === false
      );
      if (allSubProductsValid) {
        setShowError(true);
        return;
      }
    }
    try {
      if (isEditMode && productId) {
        const productPayload = {
          name: data?.name,
          description: data?.description,
          url: data?.url,
          category: data?.category,
          sellerId: data?.sellerId,
          customVariations: data?.customVariations,
        };

        await updateProductNormalSeller(productId, productPayload, dispatch);

        const initialSubProducts = data?.initialSubProducts || [];
        const currentSubProducts = data?.subProducts || [];
        const shouldUpdateSubProducts =
          currentSubProducts.length > 0 &&
          hasSubProductsChanges(initialSubProducts, currentSubProducts);

        if (shouldUpdateSubProducts) {
          const getIdentifier = (sp: any) => sp?._id || sp?.idTemp;
          
          const initialById = new Map(
            initialSubProducts
              .filter((sp: any) => getIdentifier(sp))
              .map((sp: any) => [getIdentifier(sp), sp])
          );

          const subProductsToUpdate: any[] = [];
          const subProductsToCreate: any[] = [];

          currentSubProducts.forEach((subProduct: any) => {
            const identifier = getIdentifier(subProduct);
            const initialMatch = identifier ? initialById.get(identifier) : null;
            
            if (initialMatch && !areSubProductsEqual(initialMatch, subProduct)) {
              subProductsToUpdate.push(subProduct);
            } else if (!identifier) {
              subProductsToCreate.push(subProduct);
            }
          });

          const updatePromises = subProductsToUpdate.map((subProduct: any) =>
            updateSubProductNormalSeller(
              String(subProduct._id),
              {
                variations: subProduct?.variations || {},
                images: Array.isArray(subProduct?.images) ? subProduct.images : [],
              },
              dispatch
            )
          );

          const createPromises = subProductsToCreate.map((subProduct: any) =>
            registerSubProductNormalSeller(
              {
                sellerId: data?.sellerId,
                productId,
                variations: subProduct?.variations || {},
                images: Array.isArray(subProduct?.images) ? subProduct.images : [],
              },
              dispatch
            )
          );

          await Promise.all([...updatePromises, ...createPromises]);
        }
      } else {
        await setProductNormalSeller(data, dispatch);
      }
      setData({
        sellerId: "",
        name: "",
        description: "",
        category: [],
        url: "",
        initialSubProducts: [],
      });
      setHasSubmitted(true);
    } catch (err) {
      console.error(err);
    }
  };

  useEffect(() => {
    if (
      hasSubmitted &&
      isFetching === false &&
      error === false &&
      succeed === true
    ) {
      navigate(-1);
    }
  }, [hasSubmitted, isFetching, error, succeed, navigate]);

  const [disableSubmitButton, setDisableSubmitButton] = useState(false);
  useEffect(() => {
    if (isFetching === true) {
      setDisableSubmitButton(true);
    } else setDisableSubmitButton(false);
  }, [isFetching, error]);

  const handleCloseError = () => {
    setShowError(false);
  };

  return {
    showError,
    handleSubmitNewProduct,
    handleCloseError,
    disableSubmitButton,
  };
};

export default useProductSubmission;
```

### 4.2 `use-product-data.ts`

```typescript
import { useState, useEffect } from "react";

const useProductData = (
  choosenCategories: any[],
  files: any[],
  setFiles: (files: any[]) => void
) => {
  const [data, setData] = useState<any>({
    name: "",
    description: "",
    category: [],
    url: "",
    initialSubProducts: [],
  });

  useEffect(() => {
    setData((prevValue: any) => ({
      ...prevValue,
      category: choosenCategories.map((element) => element.value),
    }));
  }, [choosenCategories]);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, images: files }));
  }, [files]);

  const [customVariations, setCustomVariations] = useState<any[]>([]);
  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, customVariations }));
  }, [customVariations]);

  const [subProducts, setSubProducts] = useState<any[]>([]);
  const [initialSubProducts, setInitialSubProducts] = useState<any[]>([]);

  useEffect(() => {
    if (subProducts.length) {
      setData((prevValue: any) => ({ ...prevValue, subProducts }));
    }
  }, [subProducts]);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, initialSubProducts }));
  }, [initialSubProducts]);

  const handleInput = (e: React.ChangeEvent<HTMLInputElement>) => {
    const id = e.target.id;
    const value = e.target.value;
    setData((prevData: any) => ({ ...prevData, [id]: value }));
  };

  const [selectedSubProduct, setSelectedSubProduct] = useState({ idTemp: "" });

  return {
    data,
    setData,
    customVariations,
    setCustomVariations,
    subProducts,
    setSubProducts,
    initialSubProducts,
    setInitialSubProducts,
    handleInput,
    selectedSubProduct,
    setSelectedSubProduct,
  };
};

export default useProductData;
```

### 4.3 `new-product-seller-page.tsx`

```typescript
import { useEffect, useRef, useState } from "react";
import { useParams } from "react-router-dom";
import { useDispatch } from "react-redux";
import { TextField } from "@mui/material";
import { useForm, Controller } from "react-hook-form";
import CustomSnackbar from "components/snackbar/snackbar";
import useImageUploader from "hooks/use-images-upload";
import { t } from "i18next";
import useProductSubmission from "../hooks/use-submit";
import {updateSubProductsProductNormalSeller} from "../api/product-normal-seller-calls";
import useProductData from "../hooks/use-product-data";
import SingleAutocomplete from "@dev-codtoop/CODTOOP-UI/src/components/atoms/autocompletes/single-autocomplete";
import MultipleAutocomplete from "@dev-codtoop/CODTOOP-UI/src/components/atoms/autocompletes/multiple-autocomplete";
import useCategoryHandler from "hooks/autocompletes-hooks/use-category";
import MediaGallery from "components/media-gallery/media-gallery";
import ImageUploader from "components/image-uploader/image-uploader";
import { PageHeader } from '../../../../../../packages/CODTOOP-UI/src/components/molecules/page-header';
import MainButton from "../../../../../../packages/CODTOOP-UI/src/components/atoms/main-button";
import { checkicon, note } from "../../../../../../packages/CODTOOP-UI/src/assets/general-Icons";
import { ProductVariations } from "../components/product-variations";
import useSellers from "hooks/autocompletes-hooks/use-sellers";
import { EnumEmployeeRole, EnumSellerRole } from "statics/enums";
import { getSingleProductNormalSeller } from "features/products-seller/api/product-normal-seller-calls";
import StyledAutocompleteGenaral from "components/mui-styled-components/autocomplete/autocomplete-general";
import MainInputField from "components/maininputfield";
import { SubHeaderS, SubHeaderM, SupportingText } from "../../../../../../packages/CODTOOP-UI/src/components/atoms/typography/typography";
import { inputHandleSearch } from "hooks/use-input-search";

type InfoValues = {
  name: string;
  description: string;
  seller: string;
  category: [];
  subProducts: [];
  url: string;
};

interface Seller {
  _id: string;
  username: string;
}

interface Category {
  value: string;
  label: string;
}

const NewProductSellerPage = () => {
  const { id } = useParams();
  const dispatch = useDispatch();
  const isEditMode = Boolean(id);
  
  const sellerSearchRef = useRef<ReturnType<typeof setTimeout>>();

  const {
    register: registerInfo,
    handleSubmit: handleSubmitInfo,
    formState: { errors: errorsInfo },
    setValue,
    watch,
    reset,
    control,
  } = useForm<InfoValues>({
    defaultValues: {
      name: "",
      description: "",
      url: "",
    },
  });

  const nameValue = watch("name");
  const descriptionValue = watch("description");
  const urlValue = watch("url");

  const { images, setImages, handleDelete } = useImageUploader();
  const [openGalery, setOpenGalery] = useState(false);
  const [isLoading, setIsLoading] = useState(isEditMode);
  const [customVariations, setCustomVariations] = useState<
    Record<string, string[]>
  >({});
  const [initialVariationOptions, setInitialVariationOptions] = useState<
    { id: string; name: string; values: string[]; isDone: boolean }[]
  >([]);

  const {
    choosenCategories,
    categoriesList,
    handleCategoriesChange,
    setChoosenCategories,
  } = useCategoryHandler();

  const { sellers, choosenSeller, setChoosenSeller, setSellers } = useSellers(
    EnumSellerRole.seller, [EnumEmployeeRole.admin, EnumEmployeeRole.am]
  );

  const {
    data,
    setData,
    subProducts,
    setSubProducts,
    initialSubProducts,
    setInitialSubProducts,
    handleInput
  } = useProductData(choosenCategories, images, setImages);

  const { showError, handleSubmitNewProduct, handleCloseError, disableSubmitButton } =
    useProductSubmission(data, setData, isEditMode, id);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, images }));
  }, [images, setData]);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, customVariations }));
  }, [customVariations, setData]);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, subProducts }));
  }, [subProducts, setData]);

  useEffect(() => {
    setData((prevValue: any) => ({ ...prevValue, initialSubProducts }));
  }, [initialSubProducts, setData]);

  useEffect(() => {
    if (choosenSeller?._id) {
      setData((prevValue: any) => ({
        ...prevValue,
        sellerId: choosenSeller._id,
      }));
    }
  }, [choosenSeller, setData]);

  useEffect(() => {
    const fetchProductData = async () => {
      if (isEditMode && id) {
        try {
          setIsLoading(true);
          const productData = await getSingleProductNormalSeller(id, dispatch);

          if (productData) {
            const product = productData._doc || productData;

            reset({
              name: product.name || "",
              description: product.description || "",
              url: product.url || "",
            });

            setData((prev: any) => ({
              ...prev,
              name: product.name || "",
              description: product.description || "",
              url: product.url || "",
              category: product.category || [],
              sellerId: product.sellerId?._id || product.sellerId || "",
              initialSubProducts: product.products || [],
              subProducts: product.products || [],
            }));

            const productImages =
              product.products?.[0]?.images || product.images || [];
            if (productImages.length) {
              setImages(productImages);
            }

            if (product.category?.length) {
              const categories = product.category.map((cat: string) => ({
                value: cat,
                label: cat,
              }));
              setChoosenCategories(categories);
            }

            if (product.products?.length) {
              setSubProducts(product.products);
              setInitialSubProducts(product.products);

              const variationsMap: Record<string, Set<string>> = {};

              product.products.forEach((subProduct: any) => {
                if (subProduct.variations) {
                  Object.entries(subProduct.variations).forEach(
                    ([key, value]) => {
                      if (!variationsMap[key]) {
                        variationsMap[key] = new Set();
                      }
                      variationsMap[key].add(value as string);
                    }
                  );
                }
              });

              const extractedOptions = Object.entries(variationsMap).map(
                ([name, valuesSet]) => ({
                  id: Math.random().toString(36).substr(2, 9),
                  name,
                  values: [...valuesSet],
                  isDone: true,
                })
              );

              if (extractedOptions.length > 0) {
                setInitialVariationOptions(extractedOptions);
                const customVars: Record<string, string[]> = {};
                extractedOptions.forEach((opt) => {
                  customVars[opt.name] = opt.values;
                });
                setCustomVariations(customVars);
              }
            }

            const sellerId = product.sellerId?._id || product.sellerId;
            const sellerUsername = product.sellerId?.username;
            if (sellerId) {
              setChoosenSeller({
                _id: sellerId,
                username: sellerUsername || "",
              });
            }
          }
        } catch (error) {
          console.error("Error fetching product:", error);
        } finally {
          setIsLoading(false);
        }
      }
    };

    fetchProductData();
  }, [
    id,
    isEditMode,
    dispatch,
    reset,
    setData,
    setImages,
    setChoosenCategories,
    setSubProducts,
    setChoosenSeller,
  ]);

  if (isLoading) {
    return (
      <div className="flex h-64 items-center justify-center">
        <SubHeaderM>{t("Loading...")}</SubHeaderM>
      </div>
    );
  }

  return (
    <div className="flex flex-col gap-2">
      <form onSubmit={handleSubmitInfo(handleSubmitNewProduct)}>
          {/* ... PageHeader and form fields ... */}
          <div className="flex flex-col gap-4">
            {/* ... Product info fields section ... */}

            <div className="flex flex-col gap-3 rounded-xl bg-white p-6">
              <SubHeaderM className="capitalize">
                {t("Product variants")}
              </SubHeaderM>
              <ProductVariations
                subProducts={subProducts}
                setSubProducts={setSubProducts}
                setCustomVariations={setCustomVariations}
                initialOptions={
                  isEditMode ? initialVariationOptions : undefined
                }
                initialSubProducts={isEditMode ? initialSubProducts : undefined}
              />
            </div>
          </div>
      </form>
    </div>
  );
};

export default NewProductSellerPage;
```

### 4.4 `single-product-seller-page.tsx`

```typescript
import { Suspense, useState, useEffect } from "react";
import { useLocation, useNavigate } from "react-router-dom";
import { HeaderS, BodyTextS, SupportingText, SubHeaderS, SubHeaderM } from "../../../../../../packages/CODTOOP-UI/src/components/atoms/typography/typography";
import {
  star, globe, label, edit, penEdit, personicon, pen, deliverytruck,
} from "../../../../../../packages/CODTOOP-UI/src/assets/general-Icons";
import { Alert, AlertProps, Snackbar, Chip } from "@mui/material";
import { t } from "i18next";
import { getSingleProductNormalSeller } from "features/products-seller/api/product-normal-seller-calls";
import useSingleFetch from "hooks/use-single-fetch";
import useSubProducts from "hooks/autocompletes-hooks/use-sub-products-v2";
import React from "react";
import ImageSwiper from "components/image-swiper/image-swiper";
import { ProductInfoCard } from "features/products-seller/components/molecules/product-info-card";
import { ProductGeneralInfo } from "features/products-seller/components/molecules/product-general-info";
import { StockCard } from "features/products-seller/components/molecules/stock-card";
import MainButton from "../../../../../../packages/CODTOOP-UI/src/components/atoms/main-button";
import { Icon } from "../../../../../../packages/CODTOOP-UI/src/components/atoms/icon";
import EditProductDialog from "features/products-seller/components/organisms/edit-product-dialog";
import { DeliveryPricesDialog } from "features/products-seller/components/organisms/dialogs";
import { PageHeader } from '../../../../../../packages/CODTOOP-UI/src/components/molecules/page-header';
import { useSelector } from "react-redux";
import { EnumMarkets } from "statics/enums";
import { updateSubProductsProductNormalSeller } from "features/products-seller/api/product-normal-seller-calls";
import { useDispatch } from "react-redux";
import CustomSnackbar from "components/snackbar/snackbar";

const NotFound = React.lazy(
  () => import("features/not-found/pages/not-found-page")
);

const SingleProductSellerPage = () => {
  const location = useLocation();
  const navigate = useNavigate();
  const dispatch = useDispatch();
  const itemId = location.pathname.split("/")[2];

  const singleDataHandeler = useSingleFetch(
    itemId,
    getSingleProductNormalSeller
  );
  const workingMarket = useSelector((state: any) => state.global.workingMarket);
  const { singleData, notFound } = singleDataHandeler;

  const subProductHandeler = useSubProducts(singleData);

  const [snackbar, setSnackbar] = useState<Pick<
    AlertProps, "children" | "severity"
  > | null>(null);

  const [openEditDialog, setOpenEditDialog] = useState(false);
  const [openDeliveryPricesDialog, setOpenDeliveryPricesDialog] = useState(false);

  const [expandedVariations, setExpandedVariations] = useState<Set<string>>(new Set());
  const [selectedSubProducts, setSelectedSubProducts] = useState<Set<string>>(new Set());
  const [isUpdating, setIsUpdating] = useState(false);

  const [snackbarOpen, setSnackbarOpen] = useState(false);
  const [snackbarMessage, setSnackbarMessage] = useState("");
  const [snackbarSeverity, setSnackbarSeverity] = useState<AlertProps["severity"]>("success");

  useEffect(() => {
    if (singleData?.products) {
      const allIds = new Set(singleData.products.map((sp: any) => sp._id));
      setSelectedSubProducts(allIds);
    }
  }, [singleData?.products]);

  useEffect(() => {
    if (singleData?.customVariations) {
      setExpandedVariations(new Set(Object.keys(singleData.customVariations)));
    }
  }, [singleData?.customVariations]);

  const handleCloseSnackbar = () => setSnackbar(null);

  const toggleExpandVariation = (variationKey: string) => {
    const newExpanded = new Set(expandedVariations);
    if (newExpanded.has(variationKey)) {
      newExpanded.delete(variationKey);
    } else {
      newExpanded.add(variationKey);
    }
    setExpandedVariations(newExpanded);
  };

  const toggleSubProductSelection = (subProductId: string) => {
    const newSelected = new Set(selectedSubProducts);
    if (newSelected.has(subProductId)) {
      newSelected.delete(subProductId);
    } else {
      newSelected.add(subProductId);
    }
    setSelectedSubProducts(newSelected);
  };

  const handleSaveSubProducts = async () => {
    if (!singleData?._id) return;
    
    setIsUpdating(true);
    try {
      const currentIds = new Set(singleData.products.map((sp: any) => sp._id));
      const selectedIds = selectedSubProducts;

      const subProductsToUpdate = singleData.products
        .filter((sp: any) => currentIds.has(sp._id) && !selectedIds.has(sp._id))
        .map((sp: any) => ({ _id: sp._id, variations: sp.variations, images: sp.images || [], isDeleted: true }));

      const subProductsToCreate = singleData.products
        .filter((sp: any) => !currentIds.has(sp._id) && selectedIds.has(sp._id))
        .map((sp: any) => ({ variations: sp.variations, images: sp.images || [] }));

      if (subProductsToUpdate.length > 0 || subProductsToCreate.length > 0) {
        const dataToSend: any = {};
        if (subProductsToUpdate.length > 0) dataToSend.subProductsToUpdate = subProductsToUpdate;
        if (subProductsToCreate.length > 0) dataToSend.subProductsToCreate = subProductsToCreate;

        await updateSubProductsProductNormalSeller(singleData._id, dataToSend, dispatch);
        await singleDataHandeler.fetchSingleData();
      }

      setSnackbarMessage(t("Sub-products updated successfully"));
      setSnackbarSeverity("success");
      setSnackbarOpen(true);
    } catch (error) {
      setSnackbarMessage(t("Failed to update sub-products"));
      setSnackbarSeverity("error");
      setSnackbarOpen(true);
    } finally {
      setIsUpdating(false);
    }
  };

  // ... rest of component with Product variations section, 
  // Custom Variations section, Sub-Products Selection section
  // and Product Info sidebar
};
```

### 4.5 `sub-product-normal-seller-edit.tsx`

```typescript
import { Button, Dialog, DialogActions, DialogContent } from "@mui/material";
import "./sub-product-normal-seller-edit.scss";
import { t } from "i18next";
import { useEffect, useState } from "react";
import { useDispatch } from "react-redux";
import { errorHandler } from "state/api-calls";
import {
  updateProductNormalSeller,
  updateSubProductsProductNormalSeller,
} from "features/products-seller/api/product-normal-seller-calls";
import { categories } from "statics/categories";
import SubProductDetail from "components/details-sub-product/details-sub-product-v2";
import ProductCards from "components/product-cards/product-cards-v2";
import CustomSnackbar from "components/snackbar/snackbar";
import useImageUploader from "hooks/use-images-upload";
import ImageUploader from "components/image-uploader/image-uploader";

interface SubProductNormalSellerEditProps {
  productInfo: any;
  handleClose: () => void;
  open: boolean;
  fetchSingleData: () => Promise<void>;
}

const SubProductNormalSellerEdit = ({
  productInfo,
  handleClose,
  open,
  fetchSingleData,
}: SubProductNormalSellerEditProps) => {
  const dispatch = useDispatch();
  const [subProducts, setSubProducts] = useState<any[]>([]);
  const [initialSubProducts, setInitialSubProducts] = useState<any[]>([]);

  useEffect(() => {
    if (productInfo?.products) {
      const initSubroducts = productInfo.products.map((element: any) => ({
        ...element,
        idTemp: "id" + Math.random().toString(16).slice(2),
        isValid: true,
      }));
      setSubProducts(initSubroducts);
      setInitialSubProducts(initSubroducts);
    }
  }, [productInfo?._id]);

  const [showError, setShowError] = useState(false);
  const handleCloseError = () => {
    setShowError(false);
  };

  const getSubProductIdentifier = (sp: any): string | null => {
    return sp?._id || sp?.idTemp || null;
  };

  const handleUpdate = async () => {
    const hasInvalidSubProducts = subProducts.some((e: any) => !e.isValid);
    if (hasInvalidSubProducts) {
      setShowError(true);
      return;
    }

    try {
      const getIdentifier = (sp: any) => sp?._id || sp?.idTemp;
      
      const initialById = new Map(
        initialSubProducts
          .filter((sp: any) => getIdentifier(sp))
          .map((sp: any) => [getIdentifier(sp), sp])
      );

      const subProductsToUpdate: any[] = [];
      const subProductsToCreate: any[] = [];

      subProducts.forEach((subProduct: any) => {
        const identifier = getIdentifier(subProduct);
        const initialMatch = identifier ? initialById.get(identifier) : null;
        
        if (initialMatch) {
          const hasChanges =
            JSON.stringify(initialMatch.variations || {}) !== JSON.stringify(subProduct.variations || {}) ||
            JSON.stringify(initialMatch.images || []) !== JSON.stringify(subProduct.images || []);
          
          if (hasChanges) {
            subProductsToUpdate.push(subProduct);
          }
        } else {
          subProductsToCreate.push(subProduct);
        }
      });

      if (subProductsToUpdate.length > 0 || subProductsToCreate.length > 0) {
        const dataToSend: any = {};

        if (subProductsToUpdate.length > 0) {
          dataToSend.subProductsToUpdate = subProductsToUpdate.map((sp: any) => ({
            _id: sp._id,
            variations: sp.variations,
            images: sp.images || [],
          }));
        }

        if (subProductsToCreate.length > 0) {
          dataToSend.subProductsToCreate = subProductsToCreate.map((sp: any) => ({
            variations: sp.variations,
            images: sp.images || [],
          }));
        }

        await updateSubProductsProductNormalSeller(
          productInfo._id,
          dataToSend,
          dispatch
        );
      }

      if (
        JSON.stringify(customVariations) !==
        JSON.stringify(productInfo?.customVariations || {})
      ) {
        const dataToSend = {
          customVariations,
        };
        await updateProductNormalSeller(productInfo._id, dataToSend, dispatch);
      }
      
      await fetchSingleData();
      handleClose();
    } catch (error) {
      errorHandler(error, dispatch);
      console.error(error);
    }
  };

  const handleCancel = () => {
    setSelectedSubProduct({ idTemp: "" });
    setCustomVariations(productInfo?.customVariations || {});
    const initSubroducts = productInfo?.products?.map((element: any) => {
      return {
        ...element,
        idTemp: "id" + Math.random().toString(16).slice(2),
        isValid: true,
      };
    });
    setSubProducts(initSubroducts || []);
    handleClose();
  };

  const [customVariations, setCustomVariations] = useState<any>(
    productInfo?.customVariations || {}
  );
  const [selectedSubProduct, setSelectedSubProduct] = useState<{
    _id?: string;
    idTemp: string;
  }>({ idTemp: "" });

  useEffect(() => {
    setCustomVariations(productInfo?.customVariations || {});
  }, [productInfo?.customVariations]);

  const details =
    productInfo?.category?.reduce(
      (accumulator: any, currentValue: string) => accumulator[currentValue],
      categories
    ) || [];

  const { images, setImages, handleDelete } = useImageUploader();

  const handleOpenGallery = () => {
    const input = document.createElement("input");
    input.type = "file";
    input.multiple = true;
    input.accept = "image/*";
    input.onchange = (e: any) => {
      const files = Array.from(e.target.files || []) as File[];
      setImages((prev) => [...prev, ...files]);
    };
    input.click();
  };

  return (
    <Dialog open={open} onClose={handleClose} maxWidth="md">
      <DialogContent className="edit-sub-products">
        <div className="edit-section">
          <div className="variations">
            <SubProductDetail
              details={details}
              images={[]}
              subProducts={subProducts}
              setSubProducts={setSubProducts}
              selectedSubProduct={selectedSubProduct}
              setSelectedSubProduct={setSelectedSubProduct}
              customVariations={customVariations}
              setCustomVariations={setCustomVariations}
              offers={undefined}
            />
          </div>
          <div className="images" style={{ minWidth: "25em" }}>
            <ImageUploader
              images={images}
              onOpenGallery={handleOpenGallery}
              onDeleteImage={handleDelete}
            />
          </div>
        </div>
        <div className="sub-products">
          {subProducts && (
            <ProductCards
              setSelectedSubProduct={setSelectedSubProduct}
              subProducts={subProducts}
              productInfo={productInfo}
            />
          )}
        </div>
      </DialogContent>
      <DialogActions>
        <Button onClick={handleCancel}>{t("cancel")}</Button>
        <Button onClick={handleUpdate}>{t("update")}</Button>
      </DialogActions>
      <CustomSnackbar
        open={showError}
        message={t("all sub-products must have the same variations")}
        severity={"warning"}
        autoHideDuration={6000}
        onClose={handleCloseError}
      />
    </Dialog>
  );
};

export { SubProductNormalSellerEdit };
export default SubProductNormalSellerEdit;
```

---

## 5. Current Issues (Detailed)

### 5.1 Issue 1: Custom Variations Not Showing Correctly in Edit Mode

When navigating to `/products-normal-seller/edit/:id`, the `ProductVariations` component receives `initialOptions` and `initialSubProducts` as props. The component initializes its internal state from these props and should display the existing custom variations as completed option rows (with Edit buttons). However, there are timing and initialization issues:

1. The `isInitialized` flag may prevent proper re-initialization if the component re-renders before the initial data is fully loaded from the API.
2. The `options` state derived from `customVariations` may not properly reflect the keys and values from the product's `customVariations` field, especially if the variation keys have trailing spaces (as seen in the example data where `"color "` has a trailing space).
3. The `extractedOptions` built from existing subproducts in `new-product-seller-page.tsx` uses `Object.entries` on each subproduct's `variations` field to reconstruct the variation map, but this may miss variation options that were defined but never used in any subproduct.

### 5.2 Issue 2: Subproducts Created from Custom Variations Not Properly Sent

The `use-submit.ts` hook is responsible for separating subproducts into two categories before sending API requests: subproducts that already exist (with `_id`) should be updated via PUT requests, and new subproducts (without `_id`) should be created via POST requests. The current implementation has the following problems:

1. The `hasSubProductsChanges` function uses `_id || idTemp` as the identifier for matching initial vs current subproducts. However, when subproducts are regenerated from custom variations in the `ProductVariations` component, the `idTemp` values are regenerated each time, making the matching unreliable.
2. The `ProductVariations` component generates combinations using `generateCombinations()` and then tries to match them against `initialSubProducts` by comparing variation values. This matching logic works for exact matches but fails when variations are modified (e.g., adding a new value to an existing variation option changes the key set).
3. When a subproduct is in the current list but NOT in the initial list (a newly selected combination), it correctly has no `_id` and should be created. But when a subproduct IS in both lists, its `_id` must be preserved and sent with the update request. The component uses `{ ...existingInitial }` which should preserve the `_id`, but this only works if the matching logic is correct.

### 5.3 Issue 3: Two Disconnected Edit Flows

There are two separate edit flows that do not communicate well with each other:

**Flow A (ProductVariations):** Used in `new-product-seller-page.tsx`. Auto-generates combinations from custom variation options. Uses checkbox selection for including/excluding subproducts. Properly tracks `selectedVariants` state and generates subproduct objects with `variations`, `images`, and `_id` when matched.

**Flow B (SubProductDetail):** Used in `sub-product-normal-seller-edit.tsx` dialog. Manual entry of variation name-value pairs. Does NOT auto-generate combinations. Uses a different state management approach with `customVariations` stored separately. The `handleUpdate` function in this dialog uses comparison of initial vs current state (after the fix) instead of relying on a `changed` flag.

These two flows need to be unified so that both properly: (1) preserve `_id` for existing subproducts, (2) differentiate between create and update operations, and (3) sync `customVariations` with the parent product record.

---

## 6. Required Fixes & Implementation Details

### 6.1 Fix: ProductVariations Component — `_id` Preservation

**File:** `features/products-seller/components/product-variations/product-variations.tsx`

The `useEffect` that generates combinations from options MUST properly match against `initialSubProducts` to preserve the `_id`. The current matching logic compares variation objects, but it needs to handle edge cases:

1. **Variation keys with trailing spaces** (e.g., `"color "` in the example data) must be trimmed before comparison, or the comparison must be space-insensitive.
2. **When options are modified** (e.g., adding a value to the `"taille"` option), the regenerated combinations must still match existing subproducts by their variation values, even though the set of possible combinations has expanded.
3. **The `allSubProducts` state** must ALWAYS include the `_id` field when a matching initial subproduct is found. The current code uses `{ ...existingInitial }` which should work, but verify that `_id` is not being stripped somewhere downstream.

### 6.2 Fix: Submit Hook — Separate Updates from Creates

**File:** `features/products-seller/hooks/use-submit.ts`

The `handleSubmitNewProduct` function must properly identify which subproducts need updating vs creating. The **current implementation** already uses the combined identifier approach (`_id || idTemp`), which is correct. Key verification points:

1. The `getIdentifier` function uses `sp?._id || sp?.idTemp` — this is correct.
2. The classification logic iterates `currentSubProducts.forEach(...)` and classifies each one:
   - If it has a matching initial entry AND its data has changed → `subProductsToUpdate` (with `_id`)
   - If it has NO matching initial entry → `subProductsToCreate` (without `_id`)
3. **Remaining issue:** When the `ProductVariations` component regenerates combinations, it may assign new `idTemp` values to subproducts that already have `_id` values. The matching must use `_id` first, then fall back to variation comparison.

### 6.3 Fix: Sub-Product Edit Dialog

**File:** `features/products-seller/components/organisms/dialogs/sub-product-normal-seller-edit.tsx`

The sub-product edit dialog has been updated to:

1. Store `initialSubProducts` separately from the current `subProducts` state so that changes can be detected by comparison rather than relying on a `changed` flag. ✅
2. When sending updates, construct the payload with `subProductsToUpdate` (array of objects each including `_id`, `variations`, `images`) and `subProductsToCreate` (array of objects each including only `variations`, `images`, without `_id`). ✅
3. Compare `customVariations` changes using `JSON.stringify` comparison against the original `productInfo.customVariations`, not just by checking key count length differences. ✅

**Remaining concern:** The dialog initializes `initialSubProducts` with `idTemp` values that are randomly generated. When comparing, the `getIdentifier` function uses `_id || idTemp`. This means that for existing subproducts that have both `_id` AND `idTemp`, the `_id` will be used for matching (which is correct). But if somehow an existing subproduct's `_id` is not preserved through the `SubProductDetail` component's editing flow, the `idTemp` would be used instead, potentially causing duplicate creates.

### 6.4 Fix: Product Data Hook — `initialSubProducts` Tracking

**File:** `features/products-seller/hooks/use-product-data.ts`

The hook now exposes `initialSubProducts` state and syncs it to the data object:

1. ✅ Added `initialSubProducts` and `setInitialSubProducts` to the hook's state and return values.
2. ✅ Added a `useEffect` that syncs `initialSubProducts` to the `data` object so that `use-submit.ts` can access it via `data.initialSubProducts`.
3. ✅ Initialized the `data` state with `initialSubProducts: []` in the default value.

### 6.5 Fix: New Product Seller Page — Initialization Order

**File:** `features/products-seller/pages/new-product-seller-page.tsx`

**CRITICAL:** The hook initialization order must be correct. `useCategoryHandler` and `useSellers` MUST be called BEFORE `useProductData`, because `useProductData` takes `choosenCategories` as a parameter:

```typescript
// ✅ CORRECT ORDER:
const { choosenCategories, ... } = useCategoryHandler();
const { sellers, choosenSeller, ... } = useSellers(...);
const { data, setData, subProducts, setSubProducts,
        initialSubProducts, setInitialSubProducts, ... } =
    useProductData(choosenCategories, images, setImages);
```

Also ensured that when fetching product data in edit mode:
- Set both `subProducts` and `initialSubProducts` to `product.products` ✅
- Added a `useEffect` that syncs `initialSubProducts` to `data.initialSubProducts` ✅
- Set `data.subProducts` in the `setData` call during fetch, not just via the `useEffect` ✅

---

## 7. API Endpoints Reference

### 7.1 Product Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/product-seller/single/:id` | Fetch single product with subproducts |
| PUT | `/product-seller/single/:id` | Update product (name, description, url, customVariations, etc.) |
| POST | `/product-seller` | Create new product |
| PUT | `/product-seller/sub-products/:id` | Update subproducts batch for a product |

### 7.2 Subproduct Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| PUT | `/sub-product-seller/single/:id` | Update a single subproduct (by `_id`) |
| POST | `/sub-product-seller` | Create a new subproduct (with `sellerId`, `productId`, `variations`, `images`) |

### 7.3 Expected Payload Format for Subproduct Updates

When updating subproducts via the batch endpoint (`PUT /product-seller/sub-products/:productId`), the payload should be structured as:

```json
{
  "subProductsToUpdate": [
    { "_id": "existing_mongo_id", "variations": {...}, "images": [...] }
  ],
  "subProductsToCreate": [
    { "variations": {...}, "images": [...] }
  ]
}
```

For individual subproduct operations, use the dedicated endpoints:
- `updateSubProductNormalSeller` for updates (requires `_id` in URL path)
- `registerSubProductNormalSeller` for creates (no `_id` needed)

> **⚠️ WARNING:** The backend API at `PUT /product-seller/sub-products/:id` may need to be updated to handle the new `subProductsToUpdate` and `subProductsToCreate` format. If the backend only supports the old `{ subProducts: [...] }` format, you may need to make individual API calls for updates and creates instead. The `use-submit.ts` already uses individual API calls (`updateSubProductNormalSeller` and `registerSubProductNormalSeller`), so it should work with the current backend.

---

## 8. Step-by-Step Fix Plan

### Step 1: Fix `use-product-data.ts` ✅ DONE

- Added `initialSubProducts` state and exposed it
- Added `useEffect` to sync `initialSubProducts` to `data` object
- Initialized `data` state with `initialSubProducts: []`

### Step 2: Fix `new-product-seller-page.tsx` ✅ DONE

- Fixed hook initialization order: `useCategoryHandler` and `useSellers` BEFORE `useProductData`
- Removed duplicate `initialSubProducts` state declaration
- Used `setInitialSubProducts` from the hook
- Added `useEffect` to sync `initialSubProducts` to `data`
- Set both `subProducts` and `initialSubProducts` during `fetchProductData`

### Step 3: Fix `use-submit.ts` ✅ DONE

- Updated `normalizeSubProductsForCompare` to include `idTemp` field
- Changed `_id` default from empty string to `null` for consistency
- Updated `hasSubProductsChanges` to use combined identifier (`_id || idTemp`)
- Updated `handleSubmitNewProduct` to use `forEach` with classification instead of filter chains
- Classified subproducts into `subProductsToUpdate` (with `_id`, data changed) and `subProductsToCreate` (no `_id`, new)

### Step 4: Fix `sub-product-normal-seller-edit.tsx` ✅ DONE

- Added `initialSubProducts` state separate from `subProducts`
- Updated `handleUpdate` to compare initial vs current using `getIdentifier` helper
- Built `subProductsToUpdate` and `subProductsToCreate` arrays
- Compared `customVariations` using `JSON.stringify`
- Updated `handleCancel` to reset `customVariations` to `productInfo` value

### Step 5: Verify `ProductVariations` Component ⚠️ NEEDS VERIFICATION

The `ProductVariations` component already handles most of the logic correctly. Verify that:

1. The combination matching against `initialSubProducts` preserves `_id`
2. The `selectedVariants` Set correctly tracks which combinations are selected
3. The `setSubProducts` callback only passes selected subproducts to the parent
4. The `setCustomVariations` callback sends the properly formatted `customVariations` object

**Specific verification needed:** In the `useEffect` at line ~181, when generating combinations and matching against `initialSubProducts`, ensure that variation keys with trailing spaces (like `"color "`) are handled properly. The matching uses `Object.keys(combo).every((key) => spVars[key] === combo[key])` which requires exact key matching — a trailing space would cause a mismatch.

### Step 6: Fix `single-product-seller-page.tsx` ✅ DONE (Enhancement)

- Added a "Custom Variations" display section showing the product's `customVariations` as read-only chips
- Added a "Sub-Products Selection" section with checkboxes for each existing subproduct
- Included a "Save Changes" button that calls `updateSubProductsProductNormalSeller` with the updated selection
- Added `CustomSnackbar` for success/error feedback

---

## 9. Remaining Issues & Concerns

### 9.1 Variation Key Trailing Spaces

The example data shows `"color "` (with a trailing space) as a key in `customVariations`. This causes issues throughout the flow:

- **In `ProductVariations`:** When extracting options from `customVariations`, the key `"color "` becomes the option name, which then generates combinations like `{ "color ": "red" }`. The matching against `initialSubProducts` requires exact key match.
- **In `new-product-seller-page.tsx`:** When building `extractedOptions` from subproduct variations, the keys are taken as-is from the subproduct's `variations` object.

**Recommendation:** Add a key-trimming step when extracting variations, or normalize the `customVariations` keys on the backend.

### 9.2 `subProducts` Sync Issue in `use-product-data.ts`

The `useEffect` for syncing `subProducts` to `data` has a condition:

```typescript
useEffect(() => {
  if (subProducts.length) {
    setData((prevValue: any) => ({ ...prevValue, subProducts }));
  }
}, [subProducts]);
```

This means if `subProducts` is an empty array (all subproducts deselected), the data won't be updated. This could cause stale data when the user deselects all subproducts. **Fix:** Remove the `if (subProducts.length)` condition.

### 9.3 Deleted Subproducts Not Handled

The current implementation handles creating new subproducts and updating existing ones, but it does NOT handle **deleting** subproducts that were in the initial list but are no longer in the current list (i.e., the user deselected them in the `ProductVariations` component).

In `use-submit.ts`, when a subproduct exists in `initialSubProducts` but NOT in `currentSubProducts`, it should be deleted via a DELETE API call. Currently, this case is silently ignored.

### 9.4 `handleSaveSubProducts` Logic in Single Product Page

The `handleSaveSubProducts` function in `single-product-seller-page.tsx` has logic that identifies subproducts to mark as deleted:

```typescript
const subProductsToUpdate = singleData.products
  .filter((sp: any) => currentIds.has(sp._id) && !selectedIds.has(sp._id))
  .map((sp: any) => ({ _id: sp._id, variations: sp.variations, images: sp.images || [], isDeleted: true }));
```

This sends `isDeleted: true` as a flag, but the backend API may not support this flag. The backend may need a separate DELETE endpoint or the `isDeleted` field needs to be handled in the batch update endpoint.

---

## 10. Testing Checklist

After implementing the fixes, verify the following scenarios work correctly:

1. **Create a new product** with custom variations (e.g., taille: S/M/L, color: red/green/blue). Verify that all 9 combinations are generated and selectable via checkboxes.

2. **Save the product.** Verify that each subproduct is created via `POST /sub-product-seller` with the correct `variations` object, `sellerId`, and `productId`.

3. **Navigate to `/products-normal-seller/edit/:id`** for the created product. Verify that the custom variations section shows the correct options (taille and color) with their values.

4. **Verify that the subproduct selection section** shows all 9 combinations with checkboxes, and the previously selected ones are checked.

5. **Deselect one combination** and add a new variation value (e.g., add XL to taille). Verify that new combinations appear and the deselected one is unchecked.

6. **Save the edits.** Verify that existing subproducts are sent with their `_id` for updating, and new subproducts are sent without `_id` for creation.

7. **Navigate to the single-product view.** Verify that the custom variations and subproduct sections display correctly.

8. **Use the sub-product edit dialog** to modify an existing subproduct's variations. Verify that the update sends the `_id` with the modified data.

> **⚠️ WARNING:** Watch out for the hook initialization order bug: `useCategoryHandler` and `useSellers` MUST be called BEFORE `useProductData`, or you will get `ReferenceError: Cannot access 'choosenCategories' before initialization` runtime error.

---

## 11. Known Pre-Existing Issues (Not Related to This Fix)

The following issues exist in the codebase but are NOT caused by the variant/subproduct fix. They are documented here for awareness but should be addressed separately:

1. **DOM nesting warnings in `ProductGeneralInfo` component:** `BodyTextS` renders a `<p>` tag but contains `SubHeaderS` which renders an `<h6>` tag. This violates HTML spec (block elements inside inline elements). Fix: Change the typography components to use `<div>` or `<span>` instead of `<p>` and `<h6>`.

2. **Similar nesting issue with `BodyTextM`:** Contains a `<div>` for the description content with `dangerouslySetInnerHTML` inside a `<p>`. Fix: Change `BodyTextM` to render a `<div>` instead of `<p>`.

3. **The `useSubProducts` hook** (`use-sub-products-v2.ts`) has a stale closure issue — it references `choosenSubProduct._id` in its `useEffect` but `choosenSubProduct` is not in the dependency array. This can cause the selected subproduct to not update correctly when the product data changes.

4. **Unused import:** `updateSubProductsProductNormalSeller` is imported in `new-product-seller-page.tsx` but not used in that component.

5. **Unused imports:** `TextField`, `StyledAutocompleteGenaral`, `checkicon`, `note` are imported in `new-product-seller-page.tsx` but may not all be actively used.
