export interface Props extends React.PropsWithChildren{
product: Product; //interface
className?: string
title?: string,
activeClass?: string;
style?: React.CSSProperties
initialValue: number;
initialValues?: InitialValues; //interfaces
value?: number;
children: ReactNode | ReactNode[];
children?: React.ReactElement | React.ReactElement[];
children: ( args: ProductCardHandlers ) => JSX.Element,

//metodos
onChange?: ( args: onChangeArgs ) => void;
metodoSinRetorno: ()=> void
metodoConReterno. ()=> number;

}
