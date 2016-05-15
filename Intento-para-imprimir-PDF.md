Se intentó imprimir desde un enlace un PDF con el calendario pero la calidad del mismo no es la mejor. Por ese motivo se opta por habilitar el botón imprimir del navegador con window.print();

//<script type="text/javascript" src="js/jspdf.min.js"></script>
//<script type="text/javascript" src="js/html2canvas.js"></script>
	
// html2canvas(document.body, {			
		// 	onrendered: function(canvas){
		// 		var imagen = canvas.toDataURL("image/jpeg");
		// 		var doc = new jsPDF();
		// 		doc.addImage(imagen, 'JPEG', -30, 0, 270, 160);
		// 		doc.save("HorarioSENA.pdf");
		// 	}

// });
